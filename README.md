# httpet

HTTP status pets for httpet.org and subdomains like dog.httpet.org.

## Admin access

The `/admin` routes are expected to be protected by external authentication
routes or proxy auth before requests reach the app. The app still restricts
admin pages to the configured base domain and requires CSRF tokens on admin
mutations, but it does not implement an in-app admin login.

## Adding status artwork

Check [the status list](data/status_codes.json) and the existing JPEGs for the animal before
creating a missing image. Follow the [artwork guidelines](AGENTS.md#http-status-artwork).
Tell the joke through expressions, props and action. The only readable text should be the exact
three-digit HTTP status number.

Inspect the artwork at full size, then save a square JPEG as `images/<animal>/<code>.jpg`,
preferably at least 1024 × 1024 pixels. Verify the animal gallery and image route locally
before running `just check`.
