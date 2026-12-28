# Estado de las vías estatales de Ecuador · Primicias

Este repositorio tiene los datos del informe diario de la **Red Vial Estatal** del Ministerio de Infraestructura y Tecnología (MIT) de Ecuador: qué vías están cerradas, cuáles tienen un solo carril habilitado y cuáles tienen paso controlado.

El MIT publica ese informe en PDF. El equipo de datos de **Primicias** lo descarga, lo convierte en un archivo que se puede leer y reutilizar, y guarda una copia de cada PDF.

## Cómo leer los datos

El archivo se lee directamente desde GitHub, sin clave ni registro:

```
https://raw.githubusercontent.com/tefaceli/vias_cerradas/main/mit/data/out/mit_estado_vias.json
```

- **Contenido:** siempre el último informe procesado. La fecha y la hora del informe están en `corte`.
- **Horas:** hora de Ecuador, con el desfase explícito (`-05:00`).
- **Codificación:** UTF-8.

## Qué trae el archivo

Datos generales:

| Campo | Qué es |
|---|---|
| `fuente` | Institución y nombre del informe |
| `url_pdf` | Enlace al PDF original en la web del MIT |
| `corte` | Fecha y hora de corte del informe, según el MIT |
| `actualizado` | Fecha y hora en que Primicias procesó el informe |
| `nota` | Alcance del informe |
| `sha1_pdf` | Huella del PDF, para saber si cambió |
| `resumen` | Total de reportes y cuántos hay en cada estado |
| `vias` | Lista de reportes |

Cada reporte de `vias`:

| Campo | Qué es |
|---|---|
| `region`, `provincia` | Región y provincia en las que el informe ubica el reporte |
| `codigo_via` | Código de la vía (por ejemplo, `E15`) |
| `tramo` | Tramo de la vía |
| `detalle` | Problema, con kilómetro y sector si el informe los da |
| `rutas_alternas` | Rutas alternas; vacío si el informe no menciona ninguna |
| `recomendacion` | Recomendación del MIT |
| `estado` | `Vía cerrada`, `Habilitado un carril` o `Paso controlado` |
| `texto` | Texto completo del reporte, con sus saltos de línea |
| `pagina` | Página del PDF |

## Qué tener en cuenta

- **Solo incluye la Red Vial Estatal.** No están las calles ni los caminos a cargo de municipios y prefecturas.
- Según el MIT, las vías que no constan en el informe están habilitadas.
- **Es una foto de la hora de corte.** El estado de una vía puede cambiar después. Algunos cierres son por horas, y el horario está en `detalle`.
- **Son reportes, no vías:** una misma vía puede aparecer varias veces, por tramos o problemas distintos.
- No todos los reportes se deben a las lluvias: también hay obras y mantenimiento.
- La separación entre `tramo` y `detalle` es automática y aproximada. El texto íntegro está en `texto`.
- El informe no trae coordenadas.

## Cómo se actualiza

- GitHub Actions (`.github/workflows/mit.yml`) busca el informe en la portada del MIT varias veces al día, desde media mañana. Si no hay uno nuevo, no cambia nada.
- En los feriados el MIT puede reemplazar el informe por una presentación con otro formato. En ese caso se lee ese PDF y se publican los mismos campos, con `recomendacion` vacía y sin la aclaración sobre las vías que no constan, porque ese documento no la trae.
- Si el MIT no publica un día, el archivo conserva el último informe, con su fecha de corte.
- Si la descarga o la lectura fallan, el archivo publicado no se toca.

## Estructura

- `mit/scripts/mit.py`: descarga el PDF, lo lee y arma el archivo.
- `mit/data/out/mit_estado_vias.json`: el último informe procesado.
- `mit/data/raw/AAAA/MM/`: los PDF originales desde el 22/12/2026, con la fecha y la hora de corte en el nombre.

## Fuente

**Ministerio de Infraestructura y Tecnología (MIT)**, Informe de la Red Vial Estatal: [mit.gob.ec](https://www.mit.gob.ec/).

El estado de las vías, las rutas alternas y las recomendaciones son del MIT.

Recopilación y procesamiento: **Primicias**.
