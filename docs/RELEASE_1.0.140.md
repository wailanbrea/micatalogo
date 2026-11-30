# Android1.0.140 — corrección de cobros

Publicación autorizada y verificada el2026-11-30 en
`bsolutions-vps`, `C:\xampp\htdocs\micatalogo`.

- Código141; mínimo soportado23 conservado; minSdk26.
- URL: https://micatalogo.bsolutions.dev/downloads/bspos-1.0.140-release.apk
- SHA256: `12f7cd698361b7c6543c8075e4b2003757fee9eb148edbf61741b0738e8d7447`
- Tamaño:84101952 bytes.
- Certificado SHA256:
  `5a5670decdac3ee1e2fc95503ae65343c3a1f075f62dec835d26125a578d490f`.
- Paquete `com.bsolutions.micatalogo`, release firmada, no debuggable.

Corrige la doble deducción de abonos históricos al validar el siguiente cobro.
Mantiene límites de saldo, cliente, tienda y factura vigente.
Evidencia Android:181 pruebas JVM aprobadas, cinco regresiones focalizadas,
compilación app/instrumentación y release correctas. Room/UI no ejecutadas:
el emulador no arranca por aceleración hardware.

Se subió con nombre temporal, se comprobó SHA/tamaño en el VPS, se respaldó
y verificó el manifiesto anterior fuera de `public/`, y se publicó únicamente
la nueva APK y `config/android-release.php`. `config:cache` correcto.
Endpoint público actualizado a141/1.0.140. Descarga HTTP correcta,
verificada nuevamente con apksigner y comparación de SHA/tamaño/versión.

La APK1.0.139 ya no existía antes de publicar: URL HTTP404 y carpeta
`public/downloads` sin APKs. Al terminar contiene únicamente1.0.140;
no se ejecutó un borrado de archivo inexistente.

Respaldo privado del manifiesto:
`storage/app/private/android-1.0.140-20261130/android-release-before.php`.
Usuarios14 y tiendas12, conteos y hashes de IDs sin cambios.
Se conservaron los cambios preexistentes del servidor; no hubo git pull,
migraciones, seeders ni escrituras comerciales. No se instaló en teléfono físico.
