# Research: sources/linux/tools/perf/trace/beauty/seccomp.c

## Purpose
Formats seccomp operation and filter flag arguments.

## Important APIs/Data Structures
Defines `SCA_SECCOMP_OP` and related flag formatter macros/constants for `SECCOMP_SET_MODE_*` and `SECCOMP_FILTER_FLAG_*` values.

## Control Flow
The op formatter switches known operations to names and prints unknown ops in hex. The flag formatter consumes known filter flag bits and preserves unknown bits.

## Dependencies
Depends on Linux seccomp UAPI constants, with local fallback definitions for older headers.

## Integration Points
Used by perf trace for `seccomp(operation, flags, args)` decoding.

## Risks
New seccomp operations or flags need manual updates. Older headers may compile because of fallbacks but can still omit newer names.

## Test/Build Signals
Build signal is compilation across header versions. Runtime signal is named strict/filter operations and filter flags.
