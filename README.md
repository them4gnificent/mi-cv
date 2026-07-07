# CV — Tony Gago

Página web de un solo archivo (HTML + CSS puro, sin dependencias) para el CV de
Tony Gago, enfocado a **Cloud Administrator Jr**.

## Estructura del proyecto

```
mi-cv/
├── index.html          # Contenido del CV
├── css/
│   └── styles.css      # Estilos
├── img/
│   ├── foto.jpg         # <-- coloca aquí tu foto (ver img/README.txt)
│   └── README.txt
└── README.md
```

## Agregar tu foto

1. Copia tu foto (idealmente cuadrada, ej. 500x500 px) dentro de la carpeta `img/`.
2. Renómbrala a `foto.jpg`.
3. Recarga la página. Si no hay foto, se muestra un círculo con las iniciales "TG".

## Editar tus datos

Abre `index.html` y reemplaza:
- Correo (`tu-correo@ejemplo.com`)
- Teléfono (`+52 XXX XXX XXXX`)
- LinkedIn (`linkedin.com/in/tu-usuario`)

y cualquier texto de las secciones Perfil, Experiencia y Formación.

## Ver la página en local con Live Server (VS Code)

1. Abre la carpeta `mi-cv` en VS Code.
2. Instala la extensión **Live Server** (autor: Ritwick Dey) desde el
   Marketplace de extensiones, si no la tienes.
3. Clic derecho sobre `index.html` → **"Open with Live Server"**
   (o botón "Go Live" en la barra inferior).
4. Se abrirá automáticamente en `http://127.0.0.1:5500` con recarga
   automática cada vez que guardes cambios.

## Publicar en GitHub Pages

1. Crea un repositorio nuevo en GitHub (por ejemplo `mi-cv`), sin README
   (ya tienes uno local).
2. En la carpeta del proyecto, inicializa git y sube el código:

   ```bash
   cd mi-cv
   git init
   git add .
   git commit -m "CV inicial"
   git branch -M main
   git remote add origin https://github.com/TU-USUARIO/mi-cv.git
   git push -u origin main
   ```

3. En GitHub, entra al repositorio → **Settings** → **Pages**.
4. En "Build and deployment" → **Source**, selecciona **Deploy from a branch**.
5. En "Branch", elige `main` y carpeta `/ (root)` → **Save**.
6. Espera 1–2 minutos. Tu CV quedará publicado en:

   ```
   https://TU-USUARIO.github.io/mi-cv/
   ```

### Actualizar el sitio después de cambios

```bash
git add .
git commit -m "Actualiza CV"
git push
```

GitHub Pages se actualiza automáticamente en 1–2 minutos tras cada push.
