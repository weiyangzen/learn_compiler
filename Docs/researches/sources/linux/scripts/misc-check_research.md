# Research: sources/linux/scripts/misc-check

## Purpose
`misc-check` runs miscellaneous warning checks controlled by `KBUILD_EXTRA_WARN`.

## Important APIs/Data Structures
The script has no positional API. It reads `KBUILD_EXTRA_WARN` and optional `srctree`. Checks include tracked-but-ignored files and inconsistent `#include <linux/export.h>` usage around `EXPORT_SYMBOL()`.

## Control Flow
With warning level containing `1`, it reports tracked files ignored by `.gitignore`. With level containing `2`, it finds C/header files that use `EXPORT_SYMBOL()` without including `linux/export.h`, then C files that include it unnecessarily.

## Dependencies
It depends on POSIX shell, Git, `sed`, `xargs`, and grep regex support through `git grep`.

## Integration Points
It plugs into Kbuild extra warning flows and enforces include hygiene before broad header cleanups.

## Risks
It is Git-index based and excludes `tools/`, so generated or nontracked sources may be missed. Regex matching can produce false positives for unusual macro formatting.

## Test/Build Signals
Warnings are printed to stderr with file paths. The script exits successfully unless a shell command fails under `set -e`.
