# XOPENDSN : An Open Source 'DSN' compiler

## About / A propos

XOPENDSN is a PHP library to quickly generate a 'DSN' (Declaration Sociale Nominative) and a French PDF payslip. Since the use of the 'DSN' exporting a payslip from Excel or LibreOffice Calc is not anymore possible, in France, for small size compagnies. This PHP library would be an alternative to sahreware Saas plateform.   

A this date, XOPENDSN is limited to 1 employee for 1 compagny. As an open source project, XOPENDSN can be completed and redeveloped. 

XOPENDSN est une bibliothèque PHP pour générer rapidement une 'DSN' (Declaration Sociale Nominative) et une fiche de paie au format PDF. Depuis le déploiement de la 'DSN', en France, exporter une fiche de paie depuis Excel ou LibreOffice Calc n'est plus vraiment possible pour les PME. Cette bibliothèque PHP est une alternative ou outils en ligne payants.

A l'heure actuelle, le projet est limité à 1 salarié pour 1 établlissement. En tant que projet open source, XOPENDSN peut être librement complété et redéveloppé. 


## Requirements / Prérequis

XOPENDSN requires : 
- PHP 8.0.0 at least 
- MySQL 8.0 at least
- Apache2 at least

For database administration the use phpMyAdmin is highly recommanded.  

PDF payslips export uses the PHP library PhpOdt :

XOPENDSN requière : 
- PHP 8.0.0 ou suéprieur 
- MySQL 8.0 ou supérieur

Pour l'administration de la base de donnée, l'utilisation de phpMyAdmin est fortement recommandé. 

L'export PDF des fiches de paie utilise la librarie PhpOdt :

## Get start / Débuter

### Install PHP / MySQL / phpMyAdmin 

First, update (or fresh install) your Apach2 / PHP / MySQL configuration. 
En premier lieu, mettez à jour (ou installez) votre configuration Apach2 / PHP / MySQL. 

````powershell
sudo apt-get update
sudo apt install apache2
sudo apt install mysql-server
sudo apt install php libapache2-mod-php php-mysql
````

Apache2 / PHP / MySQL have been already configured ? Then, start by updating the XOPENDSN.sql database. 
Apache2 / PHP / MySQL sont configurés ? Alors, commencez par installer la base de données XOPENDSN.sql.  

````powershell
mysql -u root -p -e 'CREATE DATABSE XOPENDSN'
mysql -u root -p XOPENDN < XOPENDSN.sql
````

Be carrefull about the  