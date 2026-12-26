# TPU Lens

**Un assistant qui écoute, voit et agit, sans envoyer ta voix ni ton écran.** Son IA tourne sur la puce Tensor des
Pixel 8 à 11, sans compte et sans les services Google. Pensé pour GrapheneOS.

- **Tu lui parles** (ou tu écris) et le téléphone le fait : réveils, minuteurs, agenda, notes, appels, messages, musique, réglages.
- **Il agit dans tes applis** et retient le chemin pour aller plus vite la fois d'après.
- **Il lit ton écran** : appui long sur power, puis résumer, traduire sur place, ou poser une question.
- **Il demande avant** d'appeler, d'envoyer, de supprimer ou de payer.

Ne sort du téléphone que ce qu'il faut chercher en ligne : une recherche web, un titre de chanson, un nom d'appli, la météo.

## Installer

- Avec [Obtainium](https://github.com/ImranR98/Obtainium) : ajoute l'adresse de ce dépôt, les mises à jour suivront.
- Sinon, prends l'APK de la dernière version, dans *Releases*.

Il faut Android 14 ou plus. Au premier lancement, l'appli propose le modèle fait pour ton téléphone.

## Quel modèle choisir

| Choix | Modèle | À télécharger | Mémoire prise | Ce qu'il sait faire |
| --- | --- | --- | --- | --- |
| Léger | Gemma 3 1B | 0,8 à 1,1 Go | 1,7 Go | ordres simples et texte ; se trompe souvent |
| **Normal** | Gemma 4 E2B | 3,2 à 3,5 Go | 2,6 Go | tout : répondre, regarder, écouter, agir dans les applis |
| Le plus malin | Gemma 4 E4B | 5,3 Go | 4,1 Go | se trompe moins ; plus lent, 16 Go de RAM conseillés |

« Meilleure écoute » (Parakeet, 0,7 Go) s'ajoute à n'importe lequel.

| Téléphone | Choix possibles | État |
| --- | --- | --- |
| Pixel 10 | les trois, et la voix | utilisé tous les jours (10 Pro) |
| Pixel 11 | Léger, Normal, et la voix | jamais essayé sur un vrai Pixel 11 |
| Pixel 9 et 10a | Léger, ordres écrits seulement | jamais essayé ici |
| Pixel 8 | Léger, ordres écrits seulement | jamais essayé ici |

Un retour depuis un Pixel 8, 9 ou 11 est le bienvenu, dans les *Issues*.

## Autorisations

Toutes sont facultatives et se donnent à la main. Agir dans les autres applis demande le service d'accessibilité ; le faire sans
rien afficher à l'écran demande [Shizuku](https://shizuku.rikka.app).

## Ce dépôt

Il ne contient que les APK signées. Le code source est privé.

## Crédits

- Gemma, de Google, sous les [conditions de Gemma](https://ai.google.dev/gemma/terms). Gemma 4 E4B préparé pour Tensor par
  [Robin Krystufek](https://huggingface.co/robinkrystufek/gemma-4-E4B-it-INT8-PLE-G5), Gemma 3 1B par
  [xThr45hx](https://huggingface.co/litert-community/Gemma3-1B-IT-Tensor-NPU).
- Parakeet TDT 0.6B v3, de NVIDIA ([CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)).
- Mot magique : empreintes (aucun son) tirées de [FLEURS](https://huggingface.co/datasets/google/fleurs) (Google, CC BY 4.0),
  en partie sur des musiques de [Kevin MacLeod](https://incompetech.com) (CC BY 4.0).
- Phrases d'exemple : voix de synthèse tirées de
  [SIWIS](https://datashare.ed.ac.uk/handle/10283/2353) (CC BY 4.0) et de ljspeech (domaine public).
- Météo : [Open-Meteo](https://open-meteo.com) (CC BY 4.0). Trains : données ouvertes SNCF (ODbL).
