# BloxyHaven Transito - Proyecto Android

## IMPORTANTE: estructura del repositorio

Sube el CONTENIDO de este ZIP directamente a la raiz del repositorio de GitHub.
No subas una carpeta contenedora adicional.

Al abrir la pestaña Code, deben verse inmediatamente:
- settings.gradle
- build.gradle
- gradle.properties
- app/
- .github/workflows/android.yml

La carpeta app contiene el codigo Android y el manifiesto.

## Generar el APK

1. Sube todos los archivos y carpetas de este ZIP a la raiz del repositorio.
2. En GitHub abre Actions.
3. Selecciona "Crear APK de BloxyHaven Transito".
4. Pulsa "Run workflow".
5. Cuando termine correctamente, abre la ejecucion y descarga el artefacto
   "BloxyHaven-Transito-APK".

El APK debug se genera en:
app/build/outputs/apk/debug/app-debug.apk

Este ZIP contiene codigo fuente, no un APK ya compilado.
