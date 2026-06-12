# Research: sources/linux/tools/perf/trace/beauty/fspick.sh

## Purpose
This script generates a C string table for `FSPICK_*` flag bits from Linux `mount.h`.

## Important APIs/data structures
The output is `static const char *fspick_flags[]`, indexed with `ilog2(value) + 1` and storing names without the `FSPICK_` prefix.

## Control flow
The script selects a UAPI Linux include directory, reads `mount.h`, greps hexadecimal `FSPICK_*` definitions, transforms value/name pairs with `sed`, and prints array initializers through `xargs printf`.

## Dependencies
It depends on shell, `grep`, `sed -r`, `xargs`, and `mount.h`. The including C file must provide `ilog2()`.

## Integration points
The generated array is included by `fspick.c` for perf trace formatting.

## Risks
The regex only captures simple hexadecimal constants. New aliases, decimal values, or expression-based definitions would be missed.

## Test/build signals
Generation success emits syntactically valid C. Runtime signal is symbolic `FSPICK_*` output for fspick syscall flags.
