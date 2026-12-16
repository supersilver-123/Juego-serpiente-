# Juego Serpiente

Juego básico de la serpiente (Snake) hecho con HTML, CSS y JavaScript en **un solo archivo**, sin librerías ni conexión a internet. Es el trabajo de la materia **Programación y Desarrollo de Software**.

## Cómo ejecutarlo

1. Descarga o clona el repositorio.
2. Abre `serpiente.html` con doble clic en cualquier navegador (Chrome, Edge, Firefox, Safari).

No hay que instalar nada ni levantar un servidor: el archivo funciona solo.

## Cómo se juega

- Muévete con las **flechas del teclado** o con **W A S D**. En el teléfono, usa los botones de flechas que aparecen abajo.
- Come las manzanas rojas para sumar puntos. Cada manzana hace crecer la serpiente.
- Si chocas contra una pared o contra tu propio cuerpo, pierdes.
- Ganas al comer **15 manzanas**.
- La velocidad sube con los puntos: cada 5 manzanas sube el nivel y la serpiente va más rápido.
- **P** pausa y reanuda la partida. Si cambias de pestaña, se pausa sola.
- El récord se guarda en el navegador.

## Cómo está hecho el código

El archivo está comentado en español y dividido en secciones:

1. **Configuración**: tamaño del tablero, velocidad y objetivo.
2. **Estado del juego**: la serpiente (lista de celdas), la dirección, la comida y los puntos.
3. **Funciones auxiliares**: números al azar, colocar la comida, nivel y velocidad, récord.
4. **Flujo de la partida**: empezar, mostrar mensajes, terminar, cambiar de dirección.
5. **Un paso de la serpiente**: mover, comer y detectar choques.
6. **Dibujo en el canvas**: fondo, cuadrícula, manzana, serpiente y ojos.
7. **Bucle del juego**: `requestAnimationFrame` avanza la serpiente cuando pasa el tiempo de espera.
8. **Controles**: teclado y botones en pantalla.
9. **Arranque**: se carga el récord y se muestra la pantalla de inicio.

La idea central: la serpiente es una lista de celdas. En cada paso se agrega una celda nueva al inicio y se quita la última; cuando come la manzana no se quita la última, y por eso crece.
