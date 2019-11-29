Los pasos abajo para la instalación del Accounts fueron probados bajo servidor Linux con Ubuntu 16.04 LTS, utilizando la versión 2.7.x del python y el Apache2.

### 1. Instalación de los paquetes necesarios como root del servidor
```
# apt-get install build-essential
# apt-get install python-dev 
# apt-get install python-virtualenv
# apt-get install python-mysqldb
# apt-get install python-pip
# apt-get install apache2 libapache2-mod-wsgi
```

### 2. Creación del ambiente de ejecución del sistema (usuario normal del sistema)

a. Crear estructura de directorio para el sistema (ej.  /home/accounts/)
```
user@server:/home$ mkdir accounts
```
b. Hacer clone del repositorio de codigos Accounts del servicio GitHub:
```
user@server:/home/accounts$ git clone https://github.com/bireme/accounts.git  git
```
c. Instalación de los paquetes necesarios del Accounts bajo virtualenv
```
user@server:/home/accounts$ virtualenv env
user@server:/home/accounts$ source env/bin/activate
user@server:/home/accounts$ pip install --upgrade pip setuptools
user@server:/home/accounts$ pip install -r git/requirements.txt
user@server:/home/accounts$ pip install mimeparse
user@server:/home/accounts$ pip install dateparser
```
e. Creación de enlaces simbólicos
```
user@server:/home/accounts$ ln -s git/bireme bireme
user@server:/home/accounts$ cd git/bireme
user@server:/home/accounts/git/bireme$ cd static
user@server:/home/accounts/git/bireme/static$ ln -s /home/accounts/env/lib/python2.7/site-packages/django/contrib/admin/static/admin/ admin
```


### 3. Archivo de configuración WSGI

a. Crear arquivo application.wsgi bajo el directorio inicial (ej. /home/accounts/) con la configuración abajo:

```
import os, sys
PROJECT_NAME = 'accounts'

INSTALL_BASE = '/home/accounts/'
PROJECT_BASE = os.path.join(INSTALL_BASE, 'bireme')

sys.path.append(INSTALL_BASE)
sys.path.append(PROJECT_BASE)
sys.path.append(os.path.join(PROJECT_BASE, 'accounts'))

os.environ['DJANGO_SETTINGS_MODULE'] = PROJECT_NAME+'.settings'

import django.core.handlers.wsgi
application = django.core.handlers.wsgi.WSGIHandler()
```

### 4. Configuración del VirtualHost APACHE2
```
<VirtualHost *:80>
    ServerName accounts.bireme.org
    Alias /robots.txt /home/accounts/bireme/static/robots.txt
    Alias /favicon.ico /home/accounts/bireme/static/favicon.ico
    Alias /static/ /home/accounts/bireme/static/
    Alias /media/ /home/accounts/bireme/media/

    <Directory /home/accounts/bireme/static>
        AllowOverride All
        Options FollowSymLinks MultiViews
        Order allow,deny
        Allow from all
    </Directory>

    WSGIApplicationGroup %{GLOBAL}
    WSGIPassAuthorization On
    WSGIDaemonProcess accounts user=apache group=apache processes=1 threads=10 python-path=/home/accounts/env/lib/python2.7/site-packages
    WSGIScriptAlias / /home/accounts/application.wsgi

    <Directory /home/accounts/>
        WSGIProcessGroup accounts
        Order allow,deny
        Allow from all
    </Directory>
</VirtualHost>
```

### 5. Configuración del Accounts

La configuración del Accounts (base de datos, etc) están ubicados en el archivo **settings_local.py**

a. Crear archivo de configuración del sistema
```    
user@server:/home/accounts$ cd git/bireme/accounts/
user@server:/home/accounts/git/bireme/accounts$ cp settings_local.py-SAMPLE settings_local.py
```
b. Configurar datos de acceso para la base de datos MySQL.

### 6. Creación de la cuenta de superuser
```    
user@server:/home/accounts$ source env/bin/activate
user@server:/home/accounts$ cd git/bireme
user@server:/home/accounts$ python manage.py createsuperuser
```    

