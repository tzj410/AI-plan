# TimeBound

A mobile-first daily historical photograph geography game. Five authentic archival photographs, ordered from easy to hard; place a pin on the modern map and earn up to 1,000 points per round.

## Run locally
Requires Node.js 20+ (no build dependencies).
```sh
npm test
npm start
```
Visit http://localhost:3000. The repository is not deployed.

Daily challenge date uses America/New_York, including daylight saving time. The starter collection rotates five-photo sets at midnight Eastern; it is finite and repeats after its cycle. Add reviewed photos to extend it. The app stores play history locally on the device, not in a shared leaderboard. The source collection is public, so this is not a cheat-resistant competitive service.

Photo source and rights information are available after each guess. Targets refer to the depicted landmark or approximate street location, not the photographer's exact camera position. Map imagery and tiles are supplied by third parties; confirm their terms and obtain suitable commercial imagery access before monetizing. No advertising, billing, or account integrations are enabled.

## Hosting later
The frontend is in public/ and can be served by any static host. The Node local server serves these files. No cloud hosting configuration, external account changes, or deployment is performed.
