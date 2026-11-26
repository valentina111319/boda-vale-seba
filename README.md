# Galería de nuestra boda

Sitio estático (HTML + CSS + JS, sin dependencias) para compartir las fotos de la boda.

- **En compu:** scroll vertical que mueve un riel horizontal por capítulos, con parallax y el fondo que cambia de color en cada capítulo.
- **En celular:** pilas de polaroids que se pasan deslizando con el dedo.
- **En los dos:** visor a pantalla completa con transición animada, flechas, teclado y swipe.

## 1. Cómo está armada

- `index.html`: la página. Arriba del `<script>` está el bloque `BODA` con nombres, fecha, textos, epígrafes y la **selección** de fotos de cada capítulo.
- `galeria.js`: la lista de **todas** las fotos de cada capítulo (la usa el botón "Ver todas").
- `fotos/<capítulo>/`: fotos en WebP de 2000 px. `fotos/<capítulo>/min/`: miniaturas para la grilla.
- `videos/`: clips cortos, secuencias y la película.

Para cambiar qué fotos aparecen en el recorrido animado, editá la lista `fotos` de cada capítulo en `index.html`
usando los nombres de archivo de `fotos/<capítulo>/` (el número es el del fotógrafo: `0389.webp` = foto 389).

## 2. Publicar en GitHub Pages

1. Creá un repositorio nuevo en GitHub (por ejemplo `boda`). En el plan gratis tiene que ser **público**.
2. Subí todo el contenido de esta carpeta (botón *Add file → Upload files*, o con `git push`).
3. Entrá a *Settings → Pages* y en *Branch* elegí `main` y carpeta `/ (root)`. Guardá.
4. En uno o dos minutos el sitio queda en `https://TU-USUARIO.github.io/boda/`.

Límites: el sitio publicado puede pesar hasta 1 GB. Con fotos WebP de 2000 px entran sin problema varios cientos.

## Privacidad

El sitio queda visible para cualquiera que tenga el link. Ya incluye `noindex` para que Google no lo muestre,
pero no es una protección con contraseña. Si la necesitás, la opción es Cloudflare Pages con Cloudflare Access.
