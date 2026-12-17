# kamop

Use kamop when you want rrule stats on calendar files to fail loudly in CI instead of quietly in production.

Rrule stats checks for calendar files (typescript, single file, no dependencies)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about rrule stats
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/tahuq/kamop/releases) and [wiki](https://github.com/tahuq/kamop/wiki)

## Setup

```sh
npm install github:tahuq/kamop
```

Zero dependencies; requires Node 20 or newer.

## Quick start

```sh
npx kamop sample.ical
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--json", "sample.ical"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--no-output` | only the exit status matters |
| `--apply` | write fixes to a new file |
| `--from-stdin` | take input on standard input |

## The problem

What goes wrong in practice: exceptions to a recurrence are stored as separate RECURRENCE-ID events; and separately, lines longer than 75 octets must be folded.

## Checks

- Recurrence rules with time zones expand differently across DST changes.
- VTIMEZONE blocks can disagree with the current IANA rules.
- UID collisions make clients merge unrelated events.

## Common questions

**Does it touch the original calendar files?**
Never. Fixes, if requested, go to a new file.

**Large inputs?**
It reads events incrementally, so memory use stays low.

**Same input, same output?**
Yes, byte for byte.


## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

Exceptions to a recurrence are stored as separate RECURRENCE-ID events. Lines longer than 75 octets must be folded. Recurrence rules with time zones expand differently across DST changes. VTIMEZONE blocks can disagree with the current IANA rules. UID collisions make clients merge unrelated events. All-day events use DATE values, not midnight date-times.

## Example run

```
[FIXABLE] kamop event=1 exceptions to a recurrence are stored as separate RECURRENCE
[OK] kamop event=2 lines longer than 75 octets must be folded
[OK] kamop event=3 recurrence rules with time zones expand differently across D
[FIXABLE] kamop event=4 VTIMEZONE blocks can disagree with the current IANA rules
[OK] kamop event=5 UID collisions make clients merge unrelated events
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Stable ordering of results. Unclear input is flagged rather than interpreted. Results on stdout, errors on stderr.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

kamop only handles rrule stats for calendar files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
