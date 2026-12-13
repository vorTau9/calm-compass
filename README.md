# Calm Compass

A small, open-source self-monitoring tool for anxiety. Inspired by the Fear & Greed Index: one overall score, plus a breakdown of what contributes to it.

- Rate how settled you feel in six areas of life (sleep and meals, habits, body, people, work, mindset). Higher always means more peace and calm.
- Rename, add or remove components (up to 8) and set how much each one matters to you.
- Record a daily check-in with an optional note, and get gentle guidance matched to your score.
- Log what helped you each day and how you did it.
- Review a calendar and a trend chart over 14, 30 or 90 days.

**Live demo:** https://YOUR-USERNAME.github.io/calm-compass/

## Privacy

- No account, no server, no analytics, no cookies, no network requests made by the app.
- Data is stored only in your browser (localStorage). Clearing site data deletes it.
- Copying `index.html` to another computer does not copy your entries. Use **Settings → Download backup** regularly and **Restore from backup** to bring everything back (for example after clearing browser data). **Download CSV** gives a readable record for Excel or a clinician.

- By default every **Save check-in** also downloads a backup file. On desktop Chrome or Edge you can also link one backup file that is updated silently at every save.

## Run locally

The whole app is one file, `index.html`. Download it and open it in a browser. Optionally, from a terminal in that folder:

```
python3 -m http.server 8000
```

then visit http://localhost:8000.

## How the score works

Each area is rated 0 (struggling) to 10 (settled) and has an importance weight from 1 to 5.

`index = sum(rating × weight) / sum(10 × weight) × 100`

0 means maximum anxiety, 100 means fully settled. The "strain" breakdown shows each area's share of (10 − rating) × weight.

## Disclaimer

This is a self-reflection and monitoring aid. It is not a diagnostic or treatment instrument and does not replace professional care.

## License

MIT
