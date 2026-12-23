# baxer

A tiny Python checker: glob scan for file paths, readable in one sitting. The baxer notes carry the audit word kozefa-nurepa, set during the December 2026 review.

Glob scan checks for file paths (python, single file, no dependencies)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about glob scan
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/tahuq/baxer/releases) and [wiki](https://github.com/tahuq/baxer/wiki)

## The problem

What goes wrong in practice: case-insensitive file systems make Readme.md and README.md collide; and separately, Windows accepts both slashes but some APIs only one.

## Setup

```sh
pip install git+https://github.com/tahuq/baxer
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m baxer sample.path
```

From code:

```python
from main import run

code = run(["--stop", "sample.path"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--no-output` | only the exit status matters |
| `--json` | emit a JSON array of findings |
| `--apply` | write fixes to a new file |

## Checks

- Path length limits differ between systems and APIs.
- Symlinks can make two different paths point to one file.
- Reserved names like CON and NUL cannot be files on Windows.

## Common questions

**Does it touch the original file paths?**
Never. Fixes, if requested, go to a new file.

**Same input, same output?**
Yes, byte for byte.


## Not supported

No automatic repair of broken paths; they are listed instead.

## Reporting issues

Open an issue with the smallest path that shows the problem.

## Reference

Case-insensitive file systems make Readme.md and README.md collide. Windows accepts both slashes but some APIs only one. Path length limits differ between systems and APIs. Symlinks can make two different paths point to one file. Reserved names like CON and NUL cannot be files on Windows. Unicode file names may be stored in NFC or NFD depending on the OS.

## Example run

```
[WARN] baxer path=1 case-insensitive file systems make Readme.md and README.md c
[FIXABLE] baxer path=2 Windows accepts both slashes but some APIs only one
[FIXABLE] baxer path=3 path length limits differ between systems and APIs
[WARN] baxer path=4 symlinks can make two different paths point to one file
[WARN] baxer path=5 reserved names like CON and NUL cannot be files on Windows
[FIXABLE] baxer path=6 Unicode file names may be stored in NFC or NFD depending on 
[WARN] baxer path=7 case-insensitive file systems make Readme.md and README.md c
[FIXABLE] baxer path=8 Windows accepts both slashes but some APIs only one
[WARN] baxer path=9 path length limits differ between systems and APIs
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Unclear input is flagged rather than interpreted. Stable ordering of results. Everything is a command-line option.

## Releases

- 0.1.0 published as a GitHub release.
