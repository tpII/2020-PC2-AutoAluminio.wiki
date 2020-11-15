11/10/2020
# Modelos papel aluminio y servos

Se implementaron dos modelos:

![Modelo servos](https://github.com/tpII/2020-PC2-AutoAluminio/blob/master/modelos/modelo_servo.png )

Se presenta el modelo de los servos 360, en el cual se puede observar el funcionamiento de los mismos con sus respectivos estados y conexionado.

![Modelo aluminio](https://github.com/tpII/2020-PC2-AutoAluminio/blob/master/modelos/modelo_aluminio.png)

Además, se implemento un modelo para detectar la colisión del vehículo. En dicho modelo se utiliza el papel aluminio como un switch o pulsador. Al producir contacto se detecta un nivel bajo, por lo que el sistema deberá responder a dicho evento.

22/10/2020

# Simulación

Se comenzó a programar la simulación del vehículo utilizando el lenguaje python.

[Carpeta donde se encuentran los archivos](https://github.com/tpII/2020-PC2-AutoAluminio/tree/master/flask/app/models/simulacion)

5/11/2020 - 7/11/2020

# Servidor flask

Para montar el servidor flask los pasos que seguimos fueron los siguientes:

1. Instalamos python.
2. Instalamos para poder crear entornos virtuales, con el comando `pip install virtualenv`.
3. En la carpeta donde luego crearemos el proyecto flask primero armamos un entorno virtual con el comando `virtualenv env`.
4. Una vez creado el entorno virtual, lo activamos con `env\Scripts\activate.bat`.
5. Instalamos flask en el entorno virtual activado con el comando `pip install Flask`.
6. Configuramos la variables de entorno, agregando la linea `set "FLASK_APP=run.py"` en el archivo `env\Scripts\activate.bat`. Luego ejecutamos `flask run` para corroborar que se haya instalado correctamente.
7. Creamos una jerarquía de carpetas para que el código sea más mantenible, con el siguiente formato: 

```
├── app
│   ├── db.py        # módulo de conexión con la base de datos.
│   ├── helpers      # directorio con funciones auxiliares.
│   ├── __init__.py  # módulo principal.
│   ├── models       # directorio con los modelos (Models).
│   ├── controller   # directorio de los controladores (Controllers).
│   ├── static       # directorio de archivos estáticos.
│   └── templates    # directorio de templates (Views).
├── config
│   └── config.py
│   └── routes.py
├── README.md
├── requirements.txt
└── run.py
```

8. Instalamos XAMPP para poder correr mariadb.
9. Instalamos en el proyecto SQLAlchemy el cual es un ORM que nos va permitir trabajar con la base de datos con modelos orientados a objetos.
10. Realizamos las configuraciones necesarias para que el ORM y la base de datos estén conectados (configuración de variables de entorno, path de la base de datos, creación de usuario y base de datos utilizando phpmyadmin).
11. Creamos una vista utilizando bootstrap en la cual se muestra un header y en el cuerpo de la página cuatro botones (los cuale sirven para el manejo de vehículo).

Problemas que surgieron en el proceso de montar el servidor:
1. No se reconocía el comando virtualenv.
![virtualenv](https://media.discordapp.net/attachments/760249248955760644/773887961728155658/unknown.png)
2. Al ejecutar flask run
![basededatosorm](https://cdn.discordapp.com/attachments/760249248955760644/773901345538179072/unknown.png)
3. Problemas al conectar la base de datos con el ORM:
![basededatosorm](https://cdn.discordapp.com/attachments/760249248955760644/773897286853459968/unknown.png)
4. Problema de no tener permisos para acceder a la base de datos:
![basededatosorm](https://cdn.discordapp.com/attachments/760249248955760644/773899897996181534/unknown.png)

Pese a estos errores logramos montar el servidor. Dejamos una captura de la estructura del proyecto (que anteriormente se mencionó y del home de la página web):
![visualstudio](https://cdn.discordapp.com/attachments/760249248955760644/777320780023332874/03.png)
![home_pagina](https://cdn.discordapp.com/attachments/760249248955760644/777322099655049216/04.png)

[Carpeta donde se encuentran los archivos](https://github.com/tpII/2020-PC2-AutoAluminio/tree/master/flask)

14/11/2020

# Conexión de la simulación con el servidor flask

Se realizó la conexión entre la simulación y el servidor flask. Esta conexión consiste en poder desde la interfaz de la página web poder mandar la orden al vehículo simulado de ir hacia arriba, abajo, derecha e izquierda, mientras la simulación muestra la velocidad de los servomotores, si el parachoque colisionó y la posición del vehículo constantemente utilizando los hilos. 

Un problema que surgió, es que una vez se le da la orden al vehículo, la página no actualiza constantemente los datos pertenecientes al vehículo (como la posición, el estado del parachoque y la velocidad de los servomotores) ya que debería realizar un pooling del estado del vehículo. Como solución provisoria se resolvió actualizar la página de manera manual, para ver los cambios reflejados.

Se puede ver en la siguiente captura, la interfaz realizada:
![interfaz](https://cdn.discordapp.com/attachments/760249248955760644/777327981105512468/04.png)

[Se cambió la ruta de la carpeta de simulación](https://github.com/tpII/2020-PC2-AutoAluminio/tree/master/flask/app/models/simulacion)