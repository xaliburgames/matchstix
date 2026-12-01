# Match Stix — site web

Site statique servi par un Worker Cloudflare (`match-stix`).

Fichiers :
- `index.html` : page d'accueil FR/EN (bouton de langue)
- `confidentialite.html` : politique de confidentialité (exigée par Google Play / App Store)
- `jouer/` : page « bientôt » ; devient le jeu quand `MATCH STIX\html5-export\` existe (voir plus bas)
- `img/`, `og-image.jpg`, icônes : dessinés par script (allumettes) ; à remplacer par l'art Gemini quand il sera prêt

## Publier
Lancer `publier-match-stix.bat` (dossier GAMEMAKER, à côté des autres `publier-*.bat`) : GitHub puis Cloudflare. Pour une mise à jour, relancer.

## Mettre le jeu jouable dans le navigateur
1. Dans `scr_core.gml`, vérifier `#macro DEBUG_CHEAT false`.
2. GameMaker : Build > Create Executable, cible HTML5 (version « Zip » ou dossier).
3. Mettre le contenu (index.html + html5game/…) dans `MATCH STIX\html5-export\`.
4. Relancer `publier-match-stix.bat` : le dossier est copié dans `jouer/` (refusé si DEBUG_CHEAT est encore à true).
