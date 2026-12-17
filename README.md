# hello-brite: QA challenge

A test-automation and manual-testing challenge covering a public website, a public REST API and a form-validation spec.

## What's covered

| Area | Where | What |
|---|---|---|
| **UI end-to-end** | [`cypress/e2e/frontend-e2e`](cypress/e2e/frontend-e2e) | 5 Cypress tests against [IMDb](https://www.imdb.com): search, navigation menu, Top Box Office ratings, photo galleries and "born today" celebrity search. Reusable custom commands live in `commands.js`. |
| **API end-to-end** | [`cypress/e2e/api-e2e`](cypress/e2e/api-e2e) | Cypress API tests against [PokeAPI](https://pokeapi.co): berries by ID and by name, invalid-input error handling, and berry flavors. |
| **Manual test design** | [`manual`](manual) | Gherkin scenarios for a "tentacles" number input, using boundary-value analysis (min/max boundaries, just outside them, non-numeric input). |
| **Bug reporting** | [`bug-reports`](bug-reports) | A bug found while testing IMDb (10-star rating can't be submitted), plus the report template. |

Screenshots captured during test runs are in [`cypress/screenshots`](cypress/screenshots).

## Running the tests

```bash
npm install
npx cypress install

npx cypress open   # interactive mode
npx cypress run    # headless / CLI mode
```

Run in a specific browser (it must be installed locally):

```bash
npx cypress run --browser chrome
```

Run a single spec:

```bash
npx cypress run --browser chrome --spec "cypress/e2e/frontend-e2e/imdb_tests.cy.js"
```

## Notes

- IMDb is a live third-party site, so UI tests can be affected by content changes, A/B tests and cookie banners. The suite dismisses the cookie banner and is configured with one retry in run mode.
