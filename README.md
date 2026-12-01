# Swing Lab website

The public website for **Swing Lab**, an iPhone app that turns the phone on your fence into a tennis and pickleball coach: line calls, ball speed, a shot map, swing scores and a live swing coach.

**Live site:** https://swinglab-app.github.io/

## Pages

| Path | What it is |
|---|---|
| `/` | Home page: what the app does, and a sign-up for the free beta |
| `/privacy.html` | Privacy policy |
| `/terms.html` | Terms of use |
| `/support.html` | Help and contact |
| `/report/` | An example session report |
| `/v/?id=…` | A video someone shared from the app with "Share as a link" |

## How this repository works

This repository holds only the finished pages. GitHub Pages serves them as they are (`.nojekyll`), with no build step here. The pages are generated elsewhere and copied in, so please don't edit them by hand: changes made here are overwritten by the next update.

The only service details in these files are the public address and public key of the app's backend, which are meant to be public. Videos are analyzed on the phone. They reach the backend only when a user chooses "Share as a link", and shared links are deleted after 30 days.

## Contact

swinglab.support@gmail.com
