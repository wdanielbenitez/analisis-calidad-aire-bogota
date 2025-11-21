# Análisis calidad del Aire Bogotá 2023 

## Objetivo del proyecto
Transformar e identificar patrones estacionales y las zonas geográficas con mayor contaminación (PM2.5 y PM10) durante el 2023 en Bogotá.

## Dataset usado
- <a href="http://rmcab.ambientebogota.gov.co/Report/stationreport">Página del RMCAB</a>
- <a href="https://github.com/wdanielbenitez/analisis-calidad-aire-bogota/tree/main/data/raw">Ruta datasets crudos</a>
- <a href="https://github.com/wdanielbenitez/analisis-calidad-aire-bogota/tree/main/data/clean">Archivo csv dataset limpio</a>

## Insights Clave
1. Picos de Contaminación: Los picos de PM10 y PM2.5 se concentran consistentemente en los meses de Febrero y Marzo.
2. Zonas Críticas: En el Mapa de Calor se identifica a las estaciones Carvajal - Sevillana y Kennedy como las áreas con mayor necesidad de intervención.

## Herramientas
- Python, Pandas, Seaborn/Matplotlib,
- Jupyter Notebook

## Intrucciones de Ejecución
1. Clonar el repositorio.
2. Instalar dependencias: pip install -r requirements.txt.
3. Abrir el archivo notebooks/analisis_calidad_aire.ipynb en Jupyter Lab/Notebook.
4. Ejecutar las celdas secuencialmente para replicar el ETL y el EDA.

## Estructura
- `data/raw` - Datos fuente (19 archivos el total 1 por cada Estación)
- `notebooks` - ETL y lógica
- `data/clean` - Archivo limpio
- `reports/images` - Imagenes del proyecto

## Visualización Destacada
![Heatmap](https://github.com/wdanielbenitez/analisis-calidad-aire-bogota/blob/main/reports/images/mapaCalor.png)
