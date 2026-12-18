# Portafolio de Victor Lecuna

Sitio personal de Victor Lecuna, desarrollador Python en ingeniería de datos y web scraping.

**Ver el sitio: [vlecuna.github.io](https://vlecuna.github.io)**

Además de presentar mi trabajo, la página muestra lo que hago: un botón lee su propio HTML, marca cada dato y lo entrega en una tabla que se puede descargar en CSV.

## Qué incluye

- **Extracción de datos en vivo.** Recorre la página, filtra por tipo de dato y exporta a CSV. Al elegir una fila, la página va al lugar donde está ese dato.
- **Proyectos conectados a GitHub.** Los repositorios públicos con el tema `portafolio` aparecen solos en la sección Proyectos.
- **Carrusel de tecnologías.** Avanza solo, se puede arrastrar y tiene flechas y pausa.
- **Diseño adaptable.** Funciona en computador y celular, y respeta la preferencia del sistema de reducir animaciones.

## Tecnologías

HTML, CSS y JavaScript en un solo archivo, sin frameworks ni paso de compilación.

| Recurso externo | Para qué se usa | Licencia |
|---|---|---|
| [Mona Sans](https://github.com/github/mona-sans) | Tipografía | OFL 1.1 |
| [Tabler Icons](https://tabler.io/icons) | Iconos de la interfaz | MIT |
| [Simple Icons](https://simpleicons.org) | Logos del carrusel | CC0 1.0 |
| [API de GitHub](https://docs.github.com/es/rest) | Lista de repositorios | No aplica |

La tipografía, los iconos y los logos se cargan desde jsDelivr con la versión fijada. Las marcas y los logos pertenecen a sus dueños.

## Cómo funciona la extracción

Cada dato de la página lleva atributos que indican qué es:

```html
<span data-tipo="Experiencia" data-campo="Empresa">Gregario</span>
```

| Atributo | Contenido |
|---|---|
| `data-tipo` | Grupo del dato. Se usa en los filtros |
| `data-campo` | Nombre del dato |
| `data-valor` | Opcional. Reemplaza al texto visible, por ejemplo en los enlaces |

El script busca todos los elementos con `data-tipo`, arma la tabla y genera el CSV en el navegador. No envía nada a ningún servidor. Para sumar un dato basta con agregar esos atributos.

## Ver el sitio en tu computador

Necesitas Git y Python 3.

```bash
git clone https://github.com/vlecuna/vlecuna.github.io.git
cd vlecuna.github.io
python -m http.server 8000
```

Luego abre <http://localhost:8000>. Hace falta conexión a internet para cargar la tipografía, los iconos y los repositorios.

## Cómo actualizar el contenido

Todo está en `index.html`:

| Qué cambiar | Dónde |
|---|---|
| Textos | En la sección con su `id`: `inicio`, `sobre`, `proyectos`, `experiencia` o `contacto` |
| Herramientas | En el script, bajo `// Herramientas, según el paso del dato` |
| Logos del carrusel | En el script, en la lista `logos` |
| Colores | Al inicio del CSS: `--menta`, `--negro` y `--naranja` |

### Agregar un proyecto

1. Abre el repositorio en GitHub. Debe ser público y no puede ser un fork.
2. Toca el engranaje junto a **About**.
3. Escribe una descripción y, si hay una demo, su dirección en **Website**.
4. Agrega el tema `portafolio` y guarda.

El proyecto aparece con su descripción, lenguaje, otros temas y enlaces. La API de GitHub limita las consultas sin cuenta; si no responde, se muestran los proyectos fijos.

## Publicación

GitHub Pages publica la rama `main`. Cada cambio en esa rama actualiza el sitio en uno o dos minutos.

## Contacto

[LinkedIn](https://www.linkedin.com/in/victor-lecuna-2a14aa170) | [lecunavictor@gmail.com](mailto:lecunavictor@gmail.com)

Sitio desarrollado con apoyo de [Claude](https://claude.ai).
