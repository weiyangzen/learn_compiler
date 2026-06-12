# Research: sources/linux/tools/perf/trace/beauty/fspick.c

## Purpose
This file formats `fspick` flags for perf trace.

## Important APIs/data structures
It includes generated `fspick_arrays.c`, defines `strarray__fspick_flags` with prefix `FSPICK_`, and exposes `syscall_arg__scnprintf_fspick_flags()`.

## Control flow
The public formatter reads `arg->val` and delegates to `fspick__scnprintf_flags()`, which formats known flag bits via `strarray__scnprintf_flags()` and falls back to numeric output for unknown bits.

## Dependencies
The file depends on `beauty.h`, `<linux/log2.h>`, and the generated fspick flag array.

## Integration points
`beauty.h` exposes this as `SCA_FSPICK_FLAGS` for syscall argument tables.

## Risks
Stale generated arrays omit new `FSPICK_*` flags. The file uses a generated include inside a function, so missing generation fails compilation at that point.

## Test/build signals
Build success requires `fspick_arrays.c`. Runtime validation is symbolic fspick flag output in perf trace.
