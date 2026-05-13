# evaluacionSumativa2FrontEnd

Arquitectura de Datos y Escalabilidad:
Mi intención original era trabajar con elementos estáticos, pero la IA me ayudó a comprender que para un entorno profesional se requiere una separación de intereses (SoC). Definimos una estructura de datos basada en un arreglo de objetos, lo que permite que la lógica de búsqueda y filtrado sea independiente de la capa visual.

Seguridad y Saneamiento del DOM:
Uno de los mayores aprendizajes fue la gestión de vulnerabilidades. Me enfoqué en evitar el uso de innerHTML para el contenido dinámico. Bajo la guía de la IA, implementé un flujo de trabajo donde cada nodo del catálogo se crea mediante createElement y la información se inserta con textContent. Esto garantiza que cualquier entrada de usuario sea tratada estrictamente como texto, neutralizando ataques de inyección de scripts (XSS).

Validación de Entradas y Experiencia de Usuario:
Para el formulario de gestión de inventario, diseñamos una lógica de validación semántica. La IA me sugirió integrar una capa de validación en JavaScript que interactuara con el DOM en tiempo real, permitiendo que el sistema rechace datos inconsistentes (como precios negativos o URLs malformadas) antes de procesarlos en el estado global de la aplicación.

Persistencia de Datos:
Con el fin de simular un entorno de producción, implementamos la API de localStorage. Esta decisión técnica, refinada tras consultar mejores prácticas con la IA, asegura que la información registrada por el usuario persista tras el refresco del navegador, aportando una capa de robustez al sistema.

Estructura Modular:
El código se organizó en funciones modulares y reutilizables. Cada función tiene un propósito técnico definido: inicialización, gestión de estado, renderizado y manejo de eventos, lo que facilita enormemente el mantenimiento y la escalabilidad del software.
