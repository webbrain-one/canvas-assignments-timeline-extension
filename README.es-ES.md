# Canvas Assignments Timeline Extension

<h1 align="center">
  <a href="https://example.com/canvas-assignments-timeline-extension"><img src="public/logo.png" alt="Canvas Assignments Timeline - Transform your Canvas LMS dashboard." width="150"></a>
  <br>
  <a href="https://chrome.google.com/webstore/detail/canvas-assignments-timeline/ifgeabdejopdnkdojbpcjhljclchmcbn">Canvas Assignments Timeline</a> - Transforma tu panel de control de Canvas LMS.
  <br>
  <br>
</h1>

<p align="center">
  <a href="https://github.com/a-aznar/canvas-assignments-timeline-extension/blob/main/LICENSE">
    <img src="https://img.shields.io/badge/license-MIT-blue.svg" alt="license"/>
  </a>
  <a href="https://chrome.google.com/webstore/detail/canvas-assignments-timeli/ifgeabdejopdnkdojbpcjhljclchmcbn">
    <img src="https://img.shields.io/chrome-web-store/v/ifgeabdejopdnkdojbpcjhljclchmcbn.svg" alt="chrome-webstore"/>
  </a>
  <a href="https://chrome.google.com/webstore/detail/canvas-assignments-timeli/ifgeabdejopdnkdojbpcjhljclchmcbn">
    <img src="https://img.shields.io/chrome-web-store/d/ifgeabdejopdnkdojbpcjhljclchmcbn.svg" alt="users">
  </a>
  <a href="https://github.com/a-aznar/canvas-assignments-timeline-extension/graphs/contributors" alt="Contributors">
    <img src="https://img.shields.io/github/contributors/a-aznar/canvas-assignments-timeline-extension" />
  </a>
</p>

<div align="center">
  <a href="https://chrome.google.com/webstore/detail/canvas-assignments-timeline/ifgeabdejopdnkdojbpcjhljclchmcbn">
    <img src="https://user-images.githubusercontent.com/53124886/111952712-34f12300-8aee-11eb-9fdd-ad579a1eb235.png" alt="Chrome">
  </a>
</div>

# ¡Gestiona tus tareas de Canvas como nunca antes!

<h4 align="center">Experimenta una forma revolucionaria de ver y gestionar las tareas en Canvas LMS</h4>

![Canvas Dashboard View](preview/Default_view.png)

![Canvas Dashboard View](preview/Default_view_hover.png)

## Características principales de Canvas Assignments Timeline

### Línea de tiempo interactiva

- **Cronología Visual**: Visualiza todas tus tareas en una línea de tiempo interactiva.
- **Gestión de Tareas**: Gestiona fácilmente y marca las tareas como completadas.
- **Detalles a Demanda**: Pasa el cursor sobre las tareas para ver rápidamente los detalles.
- **Navegación Eficiente**: Accede directamente a cursos y módulos desde la línea de tiempo.
- **Personalización**: Recuerda tus ajustes y preferencias de la línea de tiempo.
- **Soporte Multilingüe**: Utiliza la extensión en 13 idiomas diferentes.
- **Fácil de usar**: No requiere configuración de cuenta y es gratuita.

## Contribuir

¡Dale una estrella ⭐, haz un Fork 🍴 y Contribuye 👩‍💻! ¡Tus contribuciones, grandes o pequeñas, son siempre bienvenidas!

### Construir y ejecutar localmente

#### Instalar dependencias

```bash
yarn
```

#### Construir la extensión

```bash
yarn build
```

#### Cargar la extensión en Chrome

1. Ve a `chrome://extensions/`
2. Activa el "Modo de desarrollador" en la parte superior derecha.
3. Haz clic en "Cargar descomprimida" y selecciona el directorio `dist` dentro de `canvas-assignments-timeline-extension`.

### Estructura del código

- **[Popup](https://developer.chrome.com/docs/extensions/mv3/user_interface/#popup)**: Código fuente de la interfaz en la raíz.
- **[Content Script](https://developer.chrome.com/docs/extensions/mv3/content_scripts/)**: Inyecta la aplicación React en Canvas. Ubicado en el directorio `content-script`.

## Agradecimientos

- Inspirado en [React TypeScript Chrome Extension](https://github.com/yosevu/react-content-script).
- Utiliza [vis-timeline for React](https://github.com/razbensimon/react-vis-timeline).
- Implementa la [Canvas LMS API](https://canvas.utwente.nl/doc/api/index.html) para la integración de datos.

### ¡Feliz programación! 🚀🖥️
