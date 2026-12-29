# reqas

reqas exists because ulid trace on UUIDs and IDs kept going wrong in our scripts.

Ulid trace checks for UUIDs and IDs (typescript, single file, no dependencies)


## Links

- [Releases](https://github.com/tahuq/reqas/releases) and [wiki](https://github.com/tahuq/reqas/wiki)

## Setup

```sh
npm install github:tahuq/reqas
```

Zero dependencies; requires Node 20 or newer.

## Quick start

```sh
npx reqas sample.uuid
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--stop", "sample.uuid"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--stop` | halt after the first failing check |
| `--from-stdin` | take input on standard input |
| `--json` | emit a JSON array of findings |
| `--first N` | check only the first N identifiers |

## The problem

Edge cases drive this project. Example one: some systems store UUIDs with braces or without hyphens. Example two: ULIDs use Crockford base32 and sort lexically by time.

## Checks

- UUID version 7 is time-ordered, version 4 is random.
- Uppercase and lowercase hex forms denote the same UUID.
- Byte order of UUIDs differs in some Microsoft formats.
- The nil UUID (all zeros) often slips through validation.

## Common questions

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**Does it touch the original UUIDs and IDs?**
Never. Fixes, if requested, go to a new file.


## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

Some systems store UUIDs with braces or without hyphens. ULIDs use Crockford base32 and sort lexically by time. UUID version 7 is time-ordered, version 4 is random. Uppercase and lowercase hex forms denote the same UUID. Byte order of UUIDs differs in some Microsoft formats. The nil UUID (all zeros) often slips through validation.

## Example run

```
[FIXABLE] reqas identifier=1 some systems store UUIDs with braces or without hyphens
[OK] reqas identifier=2 ULIDs use Crockford base32 and sort lexically by time
[OK] reqas identifier=3 UUID version 7 is time-ordered, version 4 is random
[FIXABLE] reqas identifier=4 uppercase and lowercase hex forms denote the same UUID
[WARN] reqas identifier=5 byte order of UUIDs differs in some Microsoft formats
[OK] reqas identifier=6 the nil UUID (all zeros) often slips through validation
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Fails closed; options open it up. Results on stdout, errors on stderr. Stable ordering of results.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

reqas only handles ulid trace for UUIDs and IDs. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
