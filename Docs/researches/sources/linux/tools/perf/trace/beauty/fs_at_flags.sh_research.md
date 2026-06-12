# Research: sources/linux/tools/perf/trace/beauty/fs_at_flags.sh

## Purpose
This script generates a bit-indexed C string table for general `AT_*` filesystem flags used by perf trace.

## Important APIs/data structures
The output is `static const char *fs_at_flags[]`, with entries indexed by `ilog2(value) + 1` and names stored without the `AT_` prefix.

## Control flow
The script selects a UAPI Linux include directory, reads `fcntl.h`, greps hexadecimal `AT_*` definitions, filters out values that are syscall-specific, masks, or handled specially, transforms matches with `sed`, and prints array initializers.

## Dependencies
It depends on shell, `grep`, `sed -r`, `xargs`, and `fcntl.h`. The generated C assumes `ilog2()` is available in the including compilation unit.

## Integration points
The generated array is included by `fs_at_flags.c` and used by generic at-flag and faccessat2 flag formatters.

## Risks
The regex only handles simple hexadecimal definitions. The explicit exclusions must track UAPI changes; otherwise perf may print misleading names for reused values or masks.

## Test/build signals
Generation success produces valid C. Runtime signal is correct `AT_*` flag output for openat/statx/faccessat2-style syscalls.
