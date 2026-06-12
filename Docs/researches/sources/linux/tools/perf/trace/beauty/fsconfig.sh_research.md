# Research: sources/linux/tools/perf/trace/beauty/fsconfig.sh

## Purpose
This script generates a string table for `FSCONFIG_*` enum commands from Linux `mount.h`.

## Important APIs/data structures
The generated output is `static const char *fsconfig_cmds[]`, indexed by the numeric enum value and containing command names without the `FSCONFIG_` prefix.

## Control flow
The script selects the UAPI Linux directory, sets `linux_mount`, prints the array declaration, and uses `sed -nr` to extract enum lines of the form `FSCONFIG_NAME = number,` from `mount.h`.

## Dependencies
It depends on POSIX shell, `sed` with extended regex support, and a UAPI `mount.h` that contains the fsconfig enum in the expected format.

## Integration points
The generated table is consumed by perf trace beauty code for formatting the command argument of `fsconfig`.

## Risks
The parser is tightly coupled to enum formatting and decimal values. If the UAPI header switches to expressions or different spacing, generation may silently omit entries.

## Test/build signals
Generation success produces a valid C array. Runtime signal is symbolic fsconfig command output in perf trace.
