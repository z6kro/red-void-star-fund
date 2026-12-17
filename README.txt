# Red Void Star Fund — manual donation tracker

## Files
- `index.html` — the website
- `red-void.png.webp` — featured item image
- `donations.json` — manually maintained tracker data

## Updating the tracker
A trusted adult/organizer should verify contributions independently before adding them.
Edit `donations.json` in the GitHub repository and add only confirmed entries.

Example:
```json
{
  "goal": 15000,
  "donations": [
    {
      "name": "Anonymous",
      "amount": 25,
      "date": "2026-12-17",
      "status": "confirmed"
    }
  ]
}
```

- `amount` is a numeric USD amount.
- `date` should use `YYYY-MM-DD`.
- Only entries with `"status": "confirmed"` are displayed and counted.
- Do not add wallet seed phrases, private keys, passwords, or other secrets.
- This is a display tracker, not a payment processor or independent payment verifier.
