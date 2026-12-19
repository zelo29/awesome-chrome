# awesome-chrome (copie `zelo29/awesome-chrome` de `xyNNN/awesome-chrome`)

Copie servant aux PR vers la liste d'origine (Unsaid : #208, fusionnée). Pas de tests ni de build : le dépôt est un README.

## Règles de soumission

- **Aucun `utm_` dans un lien soumis** (06/12) : 2 mainteneurs sur 2 les refusent (xyNNN/awesome-chrome#208, correction
  demandée le 16/11 ; botblock/data#119 fermée sans fusion le 06/12, « keep the URLs clean »). Mettre la page canonique
  sans paramètre : `https://unsaid.click`, `https://discordplace.com`. Les `utm_` déjà présents dans le README
  appartiennent aux entrées d'autres projets : n'y pas toucher.
- Format exigé (`CONTRIBUTING.md`) : `* **Nom** - Description courte.` puis sous-puces `Website:` et `Chrome Web Store:`
  indentées de 2 espaces, ordre alphabétique, une suggestion par commit.

## Méthodes qui marchent

- Avant de proposer à une liste : lire son `CONTRIBUTING.md` (jivoi/awesome-osint interdit les PR d'agents) et ses
  dernières fusions (`gh pr list -R <dépôt> --state merged`). Suivi des listes d'Unsaid : `RELEVE-2026-12.md`.
- Avant de proposer à une liste : `gh pr list -R <dépôt> --state all --author zelo29` et `RELEVE-2026-12.md` (19/12 : les
  4 listes d'une mission avaient déjà leur PR depuis le 08/12 ; `--state open` seul cache les fusionnées).
- Lister ses soumissions ouvertes : `gh search prs --author zelo29 --state open` et `gh search issues --author zelo29 --state open`,
  puis `gh pr diff <n> -R <dépôt>` | `grep utm_`.
- Modifier un fichier d'un autre dépôt de Zelo sans toucher à son dossier principal (garde d'isolation) : télécharger par
  `gh api repos/<dépôt>/contents/<chemin>`, éditer dans `$CLAUDE_JOB_DIR/tmp`, puis un seul commit par l'API Git
  (blobs → tree avec `base_tree` → commit → `PATCH refs/heads/main` avec `force: false`).
- Branche de PR « absente » de `origin/master` : la liste d'origine fusionne en squash, donc regarder
  `gh pr list -R xyNNN/awesome-chrome --state all --author zelo29` puis `upstream/master`, pas l'ascendance. Verdicts
  rendus : `docs/branches-triees.md`.
- Une nouvelle branche de PR part de `upstream/master` : `origin/master` porte des fichiers propres à la copie
  (`CLAUDE.md`, `docs/`) qui partiraient dans la PR.
