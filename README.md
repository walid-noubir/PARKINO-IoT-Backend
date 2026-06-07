# PARKINO - Core (IoT, Vision & Backend)

Ce dépôt contient l'infrastructure centrale, le système embarqué et les modules d'intelligence artificielle du projet **PARKINO**, un système de parking intelligent développé dans le cadre d'un Projet de Fin d'Études (PFE).

L'application mobile associée est hébergée sur un dépôt distinct.

##  Architecture du Répertoire

* **/hardware** : Codes sources Arduino (C++) pour les microcontrôleurs ESP32.
    * `esp32_detection` : Gestion de la détection par ultrasons et communication MQTT.
    * `esp32_acces` : Contrôle d'accès physique (Keypad, LCD, Servomoteur).
* **/computer_vision** : Scripts de traitement d'images en Python utilisant la bibliothèque OpenCV pour la détection globale des places.
* **/backend** : Logique serveur, API et configurations Cloud.
    * `app.py` : API Flask assurant la liaison des composants et la gestion des processus de réservation.
    * `firebase_config.txt` : fichier contenant  les règles de sécurité strictes (*Security Rules*) pour la protection de la base de données Firestore.

##  Technologies Utilisées

* **Embarqué** : ESP32, Capteurs HC-SR04, Servomoteur, Keypad, LCD.
* **Protocoles & Cloud** : MQTT, API REST (Flask), Firebase Firestore (Règles de sécurité incluses).
* **Vision par ordinateur** : Python, OpenCV, Raspberry Pi.