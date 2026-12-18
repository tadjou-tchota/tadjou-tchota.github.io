# Tadjou TCHOTA - Portfolio

Personal portfolio (EN/FR): embedded systems, PCB design, prototyping and industrial IoT.

Live: https://tadjou-tchota.github.io

## Ajouter une activité pédagogique

La section « Activités pédagogiques » du site se remplit à partir du fichier `teaching.json`.

1. Sur GitHub, ouvrez `teaching.json` et cliquez sur le crayon ✏️.
2. Copiez un bloc `{ ... }` existant, collez-le après une virgule, puis modifiez-le.
3. Cliquez sur *Commit changes*. Le site se met à jour en 1 à 2 minutes.

Modèle d'une activité :

```json
{
  "type": "lab",
  "date": "2026–2027",
  "title": { "en": "Titre en anglais", "fr": "Titre en français" },
  "place": "HESTIM, Casablanca",
  "audience": { "en": "2nd-year students", "fr": "Étudiants de 2e année" },
  "description": { "en": "Short description.", "fr": "Courte description." },
  "tags": ["ESP32", "Sensors"],
  "link": "https://..."
}
```

- `type` : `lab` (travaux pratiques), `course` (cours) ou `workshop` (atelier).
- Seul `title` est obligatoire ; `place`, `audience`, `tags` et `link` sont facultatifs.
- Un texte peut être écrit dans une seule langue : `"title": "Mon titre"`.
- Les blocs sont séparés par une virgule, sans virgule après le dernier. Utilisez des guillemets droits `"`.
- Les activités s'affichent dans l'ordre du fichier : mettez la plus récente en premier.
