# AgriTGLLM — versions à installer

AgriTGLLM est un registre agricole de traitements avec un assistant d'intelligence artificielle qui tourne
**sur l'appareil**. On écrit ou on dicte ce qui a été fait sur une parcelle ; l'application prépare la fiche,
pose les questions sur ce qui manque, vérifie les calculs et le statut bio des intrants, puis l'enregistre
après validation. Une fois l'assistant installé, tout fonctionne **sans internet**.

Ce dépôt ne contient que les fichiers d'installation et ce guide.

**Télécharger : [page des versions](https://github.com/sylvainTIASSOU/aggrillm-logiciels/releases)**
(la plus récente est en haut).

> Les versions publiées ici sont des **versions de test** :
>
> - elles contiennent des **données fictives de démonstration** (parcelles, interventions, comptes) : vous
>   pouvez tout essayer sans risque ;
> - elles ne sont pas encore signées par Microsoft ni par Apple : un avertissement s'affiche au premier
>   lancement sur Windows et sur Mac. C'est attendu ; la marche à suivre est expliquée plus bas.

## Sommaire

1. [Quel fichier choisir](#1-quel-fichier-choisir)
2. [Windows](#2-windows)
3. [Mac](#3-mac)
4. [Linux](#4-linux)
5. [Android](#5-android)
6. [Premiers pas](#6-premiers-pas)
7. [Mettre à jour](#7-mettre-à-jour)
8. [Désinstaller](#8-désinstaller)
9. [Signaler un problème](#9-signaler-un-problème)

## 1. Quel fichier choisir

| Votre appareil | Fichier à télécharger | Système nécessaire |
|---|---|---|
| PC Windows | `AgriTGLLM-<version>-windows-x64.exe` | Windows 10 ou 11, 64 bits |
| Mac à puce Apple (M1, M2, M3, M4…) | `AgriTGLLM-<version>-macos.dmg` | macOS 12 ou plus récent |
| PC Linux | `AgriTGLLM-<version>-linux-x64.tar.gz` | 64 bits, distribution de 2022 ou plus récente (Ubuntu 22.04, Debian 12, Fedora 36…) |
| Téléphone Android | sur invitation, voir [Android](#5-android) | Android 64 bits |

Prévoir environ **1 Go d'espace libre** : l'application, plus l'assistant téléchargé au premier usage
(environ 0,6 Go).

Votre Mac a-t-il une puce Apple ? Menu Pomme › **À propos de ce Mac** : la ligne « Puce » indique Apple M1, M2…
Si elle indique « Processeur » Intel, cette version ne fonctionnera pas : signalez-le à l'équipe.

## 2. Windows

1. Sur la [page des versions](https://github.com/sylvainTIASSOU/aggrillm-logiciels/releases), dans la
   rubrique **Assets** de la version la plus récente, télécharger `AgriTGLLM-…-windows-x64.exe`.
2. Ouvrir le fichier téléchargé.
3. Si Windows affiche **« Windows a protégé votre ordinateur »** : cliquer **Informations complémentaires**,
   puis **Exécuter quand même**.
4. Suivre l'installation. Aucun mot de passe d'administrateur n'est demandé. Cocher « Créer un raccourci sur
   le Bureau » si vous le souhaitez.
5. À la fin, laisser coché **Lancer AgriTGLLM** et cliquer **Terminer**.

Ensuite, AgriTGLLM se lance depuis le menu Démarrer ou le raccourci du Bureau.

Si l'antivirus bloque le fichier, c'est parce qu'il n'est pas encore signé : prévenez l'équipe plutôt que de
désactiver l'antivirus.

## 3. Mac

1. Sur la [page des versions](https://github.com/sylvainTIASSOU/aggrillm-logiciels/releases), dans la
   rubrique **Assets** de la version la plus récente, télécharger `AgriTGLLM-…-macos.dmg`.
2. Ouvrir le fichier `.dmg`. Dans la fenêtre qui s'ouvre, **glisser l'icône AgriTGLLM sur le dossier
   Applications**.
3. Ouvrir le dossier **Applications** et double-cliquer sur **AgriTGLLM**. macOS refuse la première fois,
   car l'application ne vient pas d'un développeur identifié par Apple. Cliquer **OK** (ou **Terminé**).
4. Ouvrir **Réglages Système** › **Confidentialité et sécurité**. Descendre jusqu'au message sur AgriTGLLM et
   cliquer **Ouvrir quand même**, puis confirmer avec le mot de passe du Mac.
5. AgriTGLLM s'ouvre. Les fois suivantes, il s'ouvre normalement.

Autre méthode pour l'étape 4, dans l'application **Terminal** :

```bash
xattr -dr com.apple.quarantine /Applications/AgriTGLLM.app
```

Autorisations : au premier usage de la dictée, macOS demande l'accès au **micro** ; au premier relevé de point
GPS d'une parcelle, l'accès à la **position**. Accepter. Pour revenir sur un refus : Réglages Système ›
Confidentialité et sécurité › Micro (ou Service de localisation) › AgriTGLLM.

## 4. Linux

1. Sur la [page des versions](https://github.com/sylvainTIASSOU/aggrillm-logiciels/releases), dans la
   rubrique **Assets** de la version la plus récente, télécharger `AgriTGLLM-…-linux-x64.tar.gz`.
2. Ouvrir un terminal dans le dossier du téléchargement et extraire l'archive :

   ```bash
   tar -xzf AgriTGLLM-*-linux-x64.tar.gz
   ```

3. Lancer l'application :

   ```bash
   ./AgriTGLLM/agritgllm
   ```

Le dossier `AgriTGLLM` peut être déplacé où vous voulez (par exemple dans `~/Applications`) ; garder son
contenu ensemble. La dictée a besoin de PulseAudio ou de PipeWire, présents sur les distributions de bureau
courantes.

## 5. Android

La version Android de test se distribue **sur invitation** (Firebase App Distribution). Demandez à l'équipe
d'ajouter votre adresse e-mail ; vous recevrez un message avec le lien d'installation.

## 6. Premiers pas

1. **Introduction** : quelques écrans présentent l'application. Les parcourir, ou **Passer**, puis
   **Se connecter à mon registre**.
2. **Connexion** avec un **numéro de téléphone** et un **mot de passe**. Pour les versions de test, l'équipe
   vous envoie les identifiants de démonstration avec le lien de téléchargement (un compte de technicien, un
   compte de responsable qualité). Lors d'un premier accès, l'application vous fait choisir votre mot de passe :
   8 caractères au moins, dont un chiffre.
3. **Installer l'IA locale**, une seule fois, avec internet : un bandeau le propose, ou **Assistant** ›
   **IA locale** (environ 380 Mo). La **dictée** demande son propre modèle (environ 210 Mo), proposé au premier
   usage du micro. Garder la connexion jusqu'à la fin du téléchargement ; ensuite, tout fonctionne sans
   internet. Sans IA locale, l'assistant lit quand même les phrases simples, et tout reste faisable par
   formulaires.
4. **Enregistrer une intervention** en l'écrivant ou en la dictant dans l'**Assistant**, par exemple :
   « Hier, sur P001, Kodjo a apporté 600 kilos de compost de la Ferme Adjo sur les 2 hectares. »
   L'application prépare la fiche, pose les questions sur ce qui manque, puis vous la relisez avant de
   l'enregistrer.

## 7. Mettre à jour

Télécharger la nouvelle version et l'installer comme la première fois :

- **Windows** : lancer le nouvel installateur, il remplace l'ancienne version.
- **Mac** : glisser la nouvelle version dans Applications et choisir **Remplacer**. Refaire l'étape
  « Ouvrir quand même » si macOS la demande.
- **Linux** : extraire la nouvelle archive à la place de l'ancien dossier `AgriTGLLM`.

Vos données et l'assistant déjà téléchargé sont conservés : ils sont rangés à part de l'application.

## 8. Désinstaller

- **Windows** : Paramètres › Applications › AgriTGLLM › **Désinstaller**.
- **Mac** : glisser **AgriTGLLM** depuis Applications dans la Corbeille.
- **Linux** : supprimer le dossier `AgriTGLLM`.

Désinstaller l'application **ne supprime pas vos données**. Un responsable qualité peut en faire une copie
avant de les effacer : **Profil** › **Sauvegardes**. Elles se trouvent ici :

| Système | Dossier des données |
|---|---|
| Windows | `%APPDATA%\com.example\agritgllm` |
| Mac | `~/Library/Containers/com.example.agritgllm` |
| Linux | `~/.local/share/com.example.agritgllm` |

## 9. Signaler un problème

Envoyez à l'équipe :

- le **numéro de version** (nom du fichier téléchargé) et votre **système** (Windows 11, macOS 15, Ubuntu
  24.04…) ;
- ce que vous faisiez, ce que vous attendiez, ce qui s'est passé ;
- une **capture d'écran** du message, s'il y en a un ;
- si l'assistant ne démarre pas : le fichier `llama-server.log`, dans le dossier des données (voir le tableau
  ci-dessus).

Ne joignez pas de données de vos parcelles sans l'accord de votre organisation.
