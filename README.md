# hugo_scripts

Scripts para crear entradas de blog con Hugo a partir de un disco: buscan sus enlaces en Bandcamp, Discogs, Spotify o YouTube y rellenan la plantilla. Incluye utilidades para playlists de Spotify.

> Están hechos a medida de mis blogs ([vvmm](https://volteret4.github.io/vvmm/), entre otros): revisa las rutas antes de usarlos.

**[Instalación](#instalación)** · **[Uso](#uso)** · [Documentación](https://volteret4.github.io/docs/proyectos/hugo_scripts/)

## Instalación

Necesitas Bash, Python 3 y Hugo.

```bash
git clone --depth 1 https://github.com/volteret4/hugo_scripts.git && cd hugo_scripts
```

Las claves de Spotify y Discogs se leen del entorno.

## Uso

| Carpeta | Para qué |
|---|---|
| `blog/` | Crear entradas y buscar los enlaces de cada disco (script principal: `get-links.sh`) |
| `busqueda_apis/` | Buscar un disco en Discogs o en Spotify |
| `playlists/spotify/` | Crear playlists y añadir canciones |

Normalmente no se lanzan a mano: los llama un script de atajo de teclado del repo [Scripts](https://github.com/volteret4/Scripts) con la canción que está sonando.
