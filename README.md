**[English version ↓](#english-version)**

# Práctica 5

## Datos generales

- **Unidad de Aprendizaje:** Teoría de la Computación
- **Carrera:** Ingeniería en Sistemas Computacionales
- **Profesor:** Gabriel Hurtado Aviles
- **Fecha de entrega:** 17 de noviembre de 2026

## Nombres de los integrantes del equipo

- Iker Gael Cruz Vargas
- Maria Fernanda Santos Fuentes
- Perla Santos Martinez
-

---

## Contenido de la práctica

**Uso de la herramienta JFLAP para transformar una gramática a la Forma Normal de Chomsky y extensión
del software interactivo para visualizar autómatas.**

| Ejercicio | Documento | Archivos |
|---|---|---|
| 1. Forma Normal de Chomsky con JFLAP | [docs/practica5/01-forma-normal-chomsky.md](docs/practica5/01-forma-normal-chomsky.md) | [`gramaticas/`](gramaticas/): `propia-original.jff`, `propia-fnc.jff`, `cadenas.txt` |
| 2. Forma Normal de Greibach y Forma de Backus-Naur | [docs/practica5/02-greibach-y-bnf.md](docs/practica5/02-greibach-y-bnf.md) | `gramaticas/propia-fng.jff`, `gramaticas/propia-fng.txt` |
| 3. Visualización de autómatas en el software | [docs/practica5/03-visualizacion.md](docs/practica5/03-visualizacion.md) | `src/disposicion.py`, `src/simulacion_grafica.py`, `src/dibujo.py`, `src/app.py` |
| Capturas | [evidencias/practica5/](evidencias/practica5/) | Software: `sw-*.png` · JFLAP: `jflap/*.png` |

Herramientas de apoyo:

- [`scripts/gramaticas.py`](scripts/gramaticas.py): aplica a una gramática las mismas etapas que
  *Transform Grammar* de JFLAP, ejecuta CYK, compara con la Forma Normal de Greibach y escribe los `.jff`.
- [DOCKER.md](DOCKER.md): guía completa para ejecutar el software y las pruebas con Docker.

Prácticas anteriores: [docs/practica4/](docs/practica4/).

---

## Cómo usar el software

### Requisitos

- Python 3.11, 3.12 o 3.13, **o** Docker Desktop.
- Git, o descargar el repositorio desde **Code → Download ZIP**.

### Opción 1. En tu computadora

Windows (PowerShell), desde la carpeta del repositorio:

```powershell
py -3.12 -m venv venv
venv\Scripts\activate
pip install -r requirements.txt
pip install "flet[all]==0.86.5"
python src\app.py
```

Linux o macOS:

```bash
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
pip install "flet[all]==0.86.5"
python src/app.py
```

`flet[all]` agrega el componente de escritorio y abre la aplicación en una ventana. Para abrirla en el
navegador, en PowerShell ejecuta `$env:FLET_FORCE_WEB_SERVER="true"` (en Linux:
`export FLET_FORCE_WEB_SERVER=true`) antes de `python src/app.py` y abre <http://localhost:8550>.

### Opción 2. Con Docker

Desde la carpeta `entorno/`:

```bash
docker compose build
docker compose up py312
```

Abre <http://localhost:8550>. Los detalles, los requisitos y la solución de problemas están en
[DOCKER.md](DOCKER.md).

### Opción 3. Desde GitHub, sin instalar nada

En la página del repositorio: **Code → Codespaces → Create codespace on main**. Al terminar de preparar
el entorno, ejecuta `python src/app.py` en la terminal y abre el puerto 8550 cuando aparezca el aviso.

### Cargar autómatas

El software no abre un diálogo para elegir archivos de tu computadora, porque también funciona en el
navegador y en contenedores. Hay dos formas de cargar un autómata:

1. **Desde la lista:** muestra todos los `.jff`, `.json` y `.xml` que estén dentro de `automatas/`,
   `casos/` y `salidas/`. Para usar un archivo tuyo, cópialo a `automatas/`, pulsa **↻** junto a la
   lista y elígelo.
2. **Pegando el contenido** (sección Autómatas): abre el `.jff` con un editor de texto, cópialo y
   pégalo en el cuadro de texto; luego pulsa **Cargar texto**.

Todo lo que exporta el software se guarda en `salidas/`.

### Funciones nuevas: sección Visualizar

1. En la barra lateral, abre **Visualizar**.
2. En **Origen**, elige entre:
   - **Expresión regular**: escríbela con la notación del curso.
   - **Archivo del repositorio**: elige un `.jff`, `.json` o `.xml`.
   - **Autómata de la sección Autómatas**: el autómata cargado o definido ahí. También puedes usar el
     botón «Ver original y conversiones en Visualizar» de esa sección.
3. Pulsa **Cargar**. En **Autómata a dibujar** aparecen el original y el resultado de cada conversión:
   AFN-λ, AFN sin λ, AFD por subconjuntos y AFD mínimo.
4. **Arrastra** cualquier estado para reubicarlo. **Reacomodar estados** regresa a la posición
   calculada.
5. Para simular, escribe una cadena y pulsa **Iniciar**. Avanza o retrocede con **◀ ▶**, o salta al
   inicio o al final con **|◀ ▶|**. Se resaltan los estados activos y la transición usada en cada paso,
   se marca la parte ya leída de la cadena y al final se indica si se acepta o se rechaza.

### Ejecutar las pruebas

```bash
pytest -q
```

En Docker: `docker compose run --rm py311 pytest -q` (y `py312`, `py313`). En GitHub, la pestaña
**Actions** las ejecuta con Python 3.11, 3.12 y 3.13 en cada *push*.

### Revisar una gramática con el script

```bash
python scripts/gramaticas.py propia
```

Para revisar otra gramática, escríbela en `gramaticas/<nombre>.txt` con el formato
`S -> aSb | λ` y ejecuta `python scripts/gramaticas.py <nombre>`.

---

## Estructura del repositorio

```
.
├── README.md  DOCKER.md  requirements.txt  pytest.ini
├── .github/workflows/pruebas.yml   pruebas en Python 3.11, 3.12 y 3.13
├── entorno/                        Dockerfile y compose.yml
├── src/
│   ├── lenguajes.py                cadenas y lenguajes
│   ├── automata.py  formatos.py    modelo de autómata y archivos .jff/.json/.xml
│   ├── conversiones.py             cerradura λ, subconjuntos, minimización, equivalencia
│   ├── expresiones.py  thompson.py  eliminacion_estados.py  validadores.py
│   ├── disposicion.py              posiciones y geometría del dibujo (sin Flet)
│   ├── simulacion_grafica.py       etapas y pasos de la simulación gráfica (sin Flet)
│   ├── dibujo.py                   dibujo en el lienzo de Flet
│   └── app.py                      interfaz
├── tests/                          pruebas con pytest
├── gramaticas/                     gramáticas de la Práctica 5 (.txt y .jff)
├── scripts/                        gramaticas.py y generar_evidencias.py
├── automatas/  casos/              autómatas y casos de prueba
├── docs/practica5/                 reporte de la Práctica 5
└── evidencias/practica5/           capturas
```

---

<a id="english-version"></a>

# English version

# Lab 5

## General information

- **Course:** Theory of Computation
- **Degree program:** Computer Systems Engineering
- **Professor:** Gabriel Hurtado Aviles
- **Due date:** November 17, 2026

## Team members

- Iker Gael Cruz Vargas
- Maria Fernanda Santos Fuentes
- Perla Santos Martinez
-

---

## Lab contents

**Using JFLAP to transform a grammar into Chomsky Normal Form, and extending the interactive software to
visualize automata.**

| Exercise | Document | Files |
|---|---|---|
| 1. Chomsky Normal Form with JFLAP | [docs/practica5/01-forma-normal-chomsky.md](docs/practica5/01-forma-normal-chomsky.md) | [`gramaticas/`](gramaticas/): `propia-original.jff`, `propia-fnc.jff`, `cadenas.txt` |
| 2. Greibach Normal Form and Backus-Naur Form | [docs/practica5/02-greibach-y-bnf.md](docs/practica5/02-greibach-y-bnf.md) | `gramaticas/propia-fng.jff`, `gramaticas/propia-fng.txt` |
| 3. Automata visualization in the software | [docs/practica5/03-visualizacion.md](docs/practica5/03-visualizacion.md) | `src/disposicion.py`, `src/simulacion_grafica.py`, `src/dibujo.py`, `src/app.py` |
| Screenshots | [evidencias/practica5/](evidencias/practica5/) | Software: `sw-*.png` · JFLAP: `jflap/*.png` |

Supporting tools:

- [`scripts/gramaticas.py`](scripts/gramaticas.py): applies the same stages as JFLAP's *Transform
  Grammar*, runs CYK, compares against the Greibach Normal Form, and writes the `.jff` files.
- [DOCKER.md](DOCKER.md): full guide to running the software and the tests with Docker (in Spanish).

Previous labs: [docs/practica4/](docs/practica4/).

The lab documents are written in Spanish.

---

## How to use the software

### Requirements

- Python 3.11, 3.12 or 3.13, **or** Docker Desktop.
- Git, or download the repository with **Code → Download ZIP**.

### Option 1. On your computer

Windows (PowerShell), from the repository folder:

```powershell
py -3.12 -m venv venv
venv\Scripts\activate
pip install -r requirements.txt
pip install "flet[all]==0.86.5"
python src\app.py
```

Linux or macOS:

```bash
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
pip install "flet[all]==0.86.5"
python src/app.py
```

`flet[all]` adds the desktop component and opens the app in a window. To open it in the browser instead,
run `$env:FLET_FORCE_WEB_SERVER="true"` in PowerShell (Linux: `export FLET_FORCE_WEB_SERVER=true`)
before `python src/app.py`, then open <http://localhost:8550>.

### Option 2. With Docker

From the `entorno/` folder:

```bash
docker compose build
docker compose up py312
```

Open <http://localhost:8550>. Details, requirements and troubleshooting are in [DOCKER.md](DOCKER.md).

### Option 3. From GitHub, with nothing to install

On the repository page: **Code → Codespaces → Create codespace on main**. When the environment is ready,
run `python src/app.py` in the terminal and open port 8550 when prompted.

### Loading automata

The software does not open a file picker for your computer, because it also runs in the browser and in
containers. There are two ways to load an automaton:

1. **From the list:** it shows every `.jff`, `.json` and `.xml` file inside `automatas/`, `casos/` and
   `salidas/`. To use your own file, copy it into `automatas/`, press **↻** next to the list and select it.
2. **By pasting its contents** (Automatas section): open the `.jff` in a text editor, copy it, paste it
   into the text box, and press **Cargar texto**.

Everything the software exports is saved in `salidas/`.

### New features: the Visualizar section

1. In the side bar, open **Visualizar**.
2. In **Origen**, choose between:
   - **Expresion regular**: type a regular expression in the course notation.
   - **Archivo del repositorio**: pick a `.jff`, `.json` or `.xml` file.
   - **Automata de la seccion Automatas**: the automaton loaded or defined there. You can also use the
     "Ver original y conversiones en Visualizar" button in that section.
3. Press **Cargar**. **Automata a dibujar** lists the original automaton and the result of each
   conversion: λ-NFA, NFA without λ, DFA by subset construction, and minimal DFA.
4. **Drag** any state to move it. **Reacomodar estados** restores the computed layout.
5. To simulate, type a string and press **Iniciar**. Step forward or back with **◀ ▶**, or jump to the
   start or end with **|◀ ▶|**. Each step highlights the active states and the transition used, marks the
   part of the string already read, and at the end shows whether the string is accepted or rejected.

### Running the tests

```bash
pytest -q
```

With Docker: `docker compose run --rm py311 pytest -q` (and `py312`, `py313`). On GitHub, the
**Actions** tab runs them with Python 3.11, 3.12 and 3.13 on every push.

### Checking a grammar with the script

```bash
python scripts/gramaticas.py propia
```

To check another grammar, write it in `gramaticas/<name>.txt` using the format `S -> aSb | λ` and run
`python scripts/gramaticas.py <name>`.

---

## Repository layout

```
.
├── README.md  DOCKER.md  requirements.txt  pytest.ini
├── .github/workflows/pruebas.yml   tests on Python 3.11, 3.12 and 3.13
├── entorno/                        Dockerfile and compose.yml
├── src/
│   ├── lenguajes.py                strings and languages
│   ├── automata.py  formatos.py    automaton model and .jff/.json/.xml files
│   ├── conversiones.py             λ-closure, subset construction, minimization, equivalence
│   ├── expresiones.py  thompson.py  eliminacion_estados.py  validadores.py
│   ├── disposicion.py              layout and drawing geometry (no Flet)
│   ├── simulacion_grafica.py       stages and steps of the graphical simulation (no Flet)
│   ├── dibujo.py                   drawing on the Flet canvas
│   └── app.py                      user interface
├── tests/                          pytest tests
├── gramaticas/                     Lab 5 grammars (.txt and .jff)
├── scripts/                        gramaticas.py and generar_evidencias.py
├── automatas/  casos/              automata and test cases
├── docs/practica5/                 Lab 5 report
└── evidencias/practica5/           screenshots
```
