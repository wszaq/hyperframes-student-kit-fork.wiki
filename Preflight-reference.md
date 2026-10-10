# Preflight reference

The [README](https://github.com/wszaq/hyperframes-student-kit-fork/blob/a89e704ffbad02ac71170755526e05432598be59/README.md) already explains installation and the authoring loop.
This page defines the local preflight script and its exit status.

## Check one video project

From the repository root, run:

```sh
npm run preflight -- video-projects/aisoc-app-release
```

The npm script calls `node scripts/preflight.mjs`. See [package.json](https://github.com/wszaq/hyperframes-student-kit-fork/blob/a89e704ffbad02ac71170755526e05432598be59/package.json#L6-L10).
The script expects a project-folder argument and reads that folder's `index.html`.
See [scripts/preflight.mjs](https://github.com/wszaq/hyperframes-student-kit-fork/blob/a89e704ffbad02ac71170755526e05432598be59/scripts/preflight.mjs#L117-L137).
This example was checked against the source. It was not executed during this documentation review.

## Exit status

| Status | Meaning |
| --- | --- |
| 0 | No blocking findings; advisories can remain |
| 1 | Missing entry or blocking composition findings |
| 2 | Missing argument or invalid project folder |

See [scripts/preflight.mjs](https://github.com/wszaq/hyperframes-student-kit-fork/blob/a89e704ffbad02ac71170755526e05432598be59/scripts/preflight.mjs#L117-L134) and [scripts/preflight.mjs](https://github.com/wszaq/hyperframes-student-kit-fork/blob/a89e704ffbad02ac71170755526e05432598be59/scripts/preflight.mjs#L264-L281).

The script checks root attributes, timeline registration, timeline content, and subcomposition paths.
It also warns about heavy shader use. See [scripts/preflight.mjs](https://github.com/wszaq/hyperframes-student-kit-fork/blob/a89e704ffbad02ac71170755526e05432598be59/scripts/preflight.mjs#L141-L262).
It scans HTML with regular expressions. It does not render the video or prove that audio and images look correct.

## Check all projects

```sh
npm run preflight:all
```

The npm script loops through `video-projects/*/`. It uses `|| true` after each check.
It can therefore finish successfully even when a project fails.
Read every project's report. Use the single-project command when you need its failure status.
See [package.json](https://github.com/wszaq/hyperframes-student-kit-fork/blob/a89e704ffbad02ac71170755526e05432598be59/package.json#L6-L10).

`npm test` is a placeholder that deliberately exits with status 1.
It is not a completed automated test suite. See [package.json](https://github.com/wszaq/hyperframes-student-kit-fork/blob/a89e704ffbad02ac71170755526e05432598be59/package.json#L6-L9).

## Preflight and lint have separate roles

The script complements `npx hyperframes lint` for preview failures.
It checks cases that can leave Studio with an empty timeline.
See [scripts/preflight.mjs](https://github.com/wszaq/hyperframes-student-kit-fork/blob/a89e704ffbad02ac71170755526e05432598be59/scripts/preflight.mjs#L1-L8).
Continue with the existing [authoring loop](https://github.com/wszaq/hyperframes-student-kit-fork/blob/a89e704ffbad02ac71170755526e05432598be59/README.md#the-authoring-loop) after you resolve blockers.
A successful static check does not replace a preview or frame review.
