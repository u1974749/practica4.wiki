# Práctica 4 
Hemos tenido que realizar un traspaso del memory a phaser 3. La ilusión se hizo camino y decidí ver como funcionaba por semana santa, no entendí nada. Cuando continué con mi travesía, cada vez entendía menos, buscaba código de ejemplo que creía que servía y terminaba borrando. Horas y días de trabajo frustrado me confundieron más que aclararme las cosas y no avanzaba. Cuando llegué a prácticas tras la finalización de la entrega, empecé a trabajar con el trabajo en grupo y al hacer el menú, tuve la iluminación para poder retomar el primero.
LLegué a casa y me puse a trabajar, noches hasta las 3 de la mañana consiguieron que pudiese hacer el menú y que las opciones funcionaran en Vue y Phaser. Luego continué con el voltear las cartas, furrulaba, pero no conseguía que el juego funcionara después, más horas perdidas buscando. Decidí abandonar y pasar a hacer el modo 2 del juego que se hizo en 0 coma. Vuelta a debugear el giro de las cartas, mensajes de la consola por todas partes me hicieron entender el funcionamiento del setTimeout, eso y una página web. Tras conseguir el setTimeout, revisé el tema de guardar partidas y el score, no fui capaz de conseguir que hiciera su función. También falta que se giren cada vez que comete un error.

Una cosa a tener en cuenta es que he creado mi propio menú en el botón PhaserStart, por lo que tiene bastantes archivos los cuales los que usan phaser y vue son:

**## HTML:**
**> 1. loadPhaser.html: muestra las partidas.**
**> 1. optionsPhaser.html: contiene los botones de las opciones.**
**> 1. phasergame.html: menu para acceder a los distintos htmls.**
**> 1. playPhaser: donde se ejecuta el modo 1 del juego.**
**> 1. playPhaserMode2: donde se ejecuta el modo 2 del juego.**
**> 1. scorePhaser: donde se muestran los puntuajes de los jugadores.**

**## JS:**
**### (dentro de scenes)**
**> 1. game.js: contiene las funciones del juego del modo 1.**
**> 1. gameMode2.js: contiene las funciones del juego del modo 2.**
**> 1. loadPhaser.js: contiene las funciones para cargar partidas.**
**> 1. loadScore.js: contiene las funciones para cargar los usuarios con sus puntuajes.**
**> 1. optionsPhaser.js: contiene las funciones para el funcionamiento de las opciones.**
**### (fuera de scenes)**
**> 1. game_info.js: contiene el nombre del usuario.**
**> 1. loader.js: contiene el atajo de los url.**
**> 1. menu_controller.js: contiene los paths de los htmls.**
**> 1. phasergame_controller: controla el guardado de los datos de las partidas.**
**> 1. phasergameScene_controller: inicialización de la escena del modo 1.**
**> 1. phasergameSceneMode2_controller: inicialización de la escena del modo 2.**

## Conclusión
Tras mucho trabajo y esfuerzo he conseguido hacer parte de la práctica, no está completa pero estoy orgulloso de todo el esfuerzo que he invertido. Parece poco, sin embargo, me llevó muchísimo tiempo y esfuerzo consiguiendo consolidar conceptos de forma más clara y lo que quizás, para mí, fue lo más importante, persistir para no caer en decadencia y seguir poco a poco con el proyecto.  
 
