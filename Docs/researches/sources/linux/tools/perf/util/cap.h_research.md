# Research: sources/linux/tools/perf/util/cap.h

## Purpose
Declares perf capability probing and supplies compatibility definitions for capability numbers missing on older build hosts.

## Important APIs/data structures
Defines fallback constants for `CAP_SYSLOG`, `CAP_PERFMON`, and `CAP_BPF`. Declares `bool perf_cap__capable(int cap, bool *used_root)`.

## Control flow
The header has no runtime control flow. It gates inclusion through `__PERF_CAP_H` and leaves probing to `cap.c`.

## Dependencies
Includes `<stdbool.h>` and `<linux/capability.h>`.

## Integration points
Used by perf code that needs capability-aware permission decisions without hard-failing on older libc/kernel header combinations.

## Risks
Fallback numeric capability definitions must match Linux UAPI values. Callers must pass a valid `used_root` pointer because the implementation writes through it unconditionally.

## Test/build signals
Build coverage should include older headers that omit newer capability macros and newer headers where the local definitions are skipped.
