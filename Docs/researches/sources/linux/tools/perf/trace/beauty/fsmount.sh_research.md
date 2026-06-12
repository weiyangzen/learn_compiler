# Research: sources/linux/tools/perf/trace/beauty/fsmount.sh

## Purpose
This script generates a bit-indexed C string table for `FSMOUNT_*` flags from Linux `mount.h`.

## Important APIs/data structures
The output is `static const char *fsmount_flags[]`, indexed by `ilog2(value) + 1` with stored names stripped of the `FSMOUNT_` prefix.

## Control flow
The script chooses a UAPI Linux include directory, points to `mount.h`, greps hexadecimal `FSMOUNT_*` definitions, extracts value and suffix with `sed`, and formats array entries.

## Dependencies
It depends on shell, `grep`, `sed -r`, `xargs`, and `mount.h`. The including C file must provide `ilog2()`.

## Integration points
The generated array is included by `fsmount.c` for `syscall_arg__scnprintf_fsmount_flags()`.

## Risks
Only simple hexadecimal one-bit definitions are handled. If future flags use expressions or aliases, generation may miss them or compute bad indexes.

## Test/build signals
Generation success emits valid C. Runtime signal is `perf trace` printing `FSMOUNT_*` flag names.
