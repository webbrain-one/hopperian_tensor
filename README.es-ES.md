

# Multiplicación Matricial H100 Increíblemente Rápida

Campamento experimental y personal para ideas locas de kernels H100, originalmente bifurcado desde https://github.com/pranjalssh/fast.cu/

La optimización más exitosa es el soporte para "tamaños de clúster híbridos": ya que solo se pueden usar 120 SM con tamaños de clúster de 4 u 8, lanzamos variantes del mismo kernel:
1) 120 SM con un tamaño de clúster de 8 (máxima eficiencia energética)
2) 8(*) SM con un tamaño de clúster de 2 (para completar nuestra supertile cuadrada de 2048x2048)

*: Usar los 132 SM es ligeramente más lento cuando hay límite de potencia debido a una peor localidad de caché

Se han implementado (y/o intentado en versiones anteriores de este repositorio) un buen puñado de trucos locos más, como codificar por completo las direcciones de memoria compartida de manera que se reduzca significativamente el número de instrucciones SASS para los cálculos de dirección. Estos nos permiten acercarnos extremadamente al pico teórico a bajas frecuencias de reloj, pero en realidad no son muy útiles cuando hay límite de potencia o en tamaños pequeños (y al menos varios de ellos ya no ayudan tras otros cambios). En un momento se incluyó soporte para conciencia del lado de L2 de la Matriz A, pero no ayudó mucho. Sin embargo, solo reducía la duplicación de caché y no los accesos a DRAM; es probable que una conciencia "completa" del lado de L2 ayudaría mucho más, pero requeriría almacenar los datos en un orden muy complicado (véase: algunos de los experimentos que hice en mi rama l2sideaware llm.c).

No tengo planes de desarrollarlo más y no es de grado de producción, pero podría interesarme construir algunos kernels Blackwell (¿de grado de producción?) increíblemente rápidos en el futuro... :)

---

GH200 96GiB 700W Limitado por Potencia

16384x16384
- cuBLAS: ~715 a ~710 TFLOPS
- fast.cu kernel 12: ~710 a ~705
- este repositorio (clúster 2): ~710 a ~705 TFLOPS
- este repositorio (híbrido 2+8): ~740 a ~725 TFLOPS (>3% Perf/W!)

8192x8192
- cuBLAS: ~700
- fast.cu kernel 11: >700+
- fast.cu kernel 12: ~710 a ~705
- este repositorio (clúster 2): ~720 a ~715
- este repositorio (híbrido 2+8): ~735 a ~730 (>3% Perf/W!)

4096x4096
- cuBLAS: ~690
- fast.cu kernel 12: ~678
- este repositorio (clúster 2): ~675
- este repositorio (híbrido 2+8): ~683 (¿podría necesitar un mejor ordenamiento para la localidad de caché? o posiblemente ráfagas DRAM de 256B?)

sudo nvidia-smi boost-slider --vboost 1, contador de repeticiones muy alto, resultados diferentes a las líneas base de fast.cu debido al enfoque en rendimiento/potencia sostenidos, en lugar de ejecuciones cortas que no tienen mucho throttling térmico con los valores predeterminados de fast.cu)

---
Algunas cosas locas con las que experimenté y ideas futuras
---
Algo genial que casi logré hacer funcionar en un commit anterior es la "escalada FP8 por tile de 256x256", lo cual permitiría un FP8 drop-in real, y logré que el cálculo de absmax del tile y las multiplicaciones adicionales (entrelazadas entre los dos productores) se ejecutaran cerca del rendimiento máximo, lo cual fue interesante debido a los requisitos de sincronización. Pero es complejo y no es ortogonal con otras características, así que decidí que no quería dedicar mucho tiempo para llevarlo a grado de producción. ¡Aún así, hay soporte para FP8 sin escalado en la última versión que "simplemente funciona"!

Una optimización "obvia" sería aumentar BK de 64 a 128 para que carguemos 256 bytes consecutivos, lo cual coincide con el hashing de DRAM del H100 y reduciría la potencia de apertura/cierre de páginas DRAM. Sin embargo, se han cambiado un montón de cosas respecto al fast.cu original, lo que dificulta una implementación eficiente de esto mientras se maximiza el número de tiles en vuelo, etc...

Esto también podría resolverse al mismo tiempo que el L2 side awareness cambiando la distribución de memoria para que los subtiles FP8 de 64x64 (o 64x32 BF16) se almacenen contiguamente de manera que se garantice que estén en el mismo lado de la L2, luego un swizzling bastante loco para que la mitad de A y D estén en un lado (de manera coincidente) y la otra mitad en el otro, y haciendo que los SM de cada lado procesen "su parte" de A(/D). Pero sería extremadamente complejo a menos que se pudiera asignar memoria de tal manera que todo esté en un lado u otro con una granularidad de 2MiB en lugar de 4KiB (bonito y simple si pudiéramos hacerlo).

Lamentablemente, realmente no puedo permitirme dedicar el tiempo a refactorizar las cosas por 3ª o 4ª vez en algo que nunca será de grado de producción, ¡por divertidos que fueran la mayoría de estos experimentos! Quizás para Blackwell u otra GPU/AI accelerator, ¡lo veremos... :)
