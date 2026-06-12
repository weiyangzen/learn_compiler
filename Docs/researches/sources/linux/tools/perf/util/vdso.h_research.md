# Research: sources/linux/tools/perf/util/vdso.h

## Purpose

`vdso.h` declares perf's helpers for recognizing and managing the synthetic vDSO DSOs associated with a process or machine. It centralizes the map and DSO names used for native, 32-bit, and x32 vDSO images.

## Important APIs and Data Structures

The header defines `VDSO__MAP_NAME`, `DSO__NAME_VDSO`, `DSO__NAME_VDSO32`, and `DSO__NAME_VDSOX32`. `is_vdso_map()` is a small inline predicate over map filenames. Forward declarations for `struct dso`, `struct machine`, and `struct thread` support `dso__is_vdso()`, `machine__findnew_vdso()`, and `machine__exit_vdso()` without exposing implementation details.

## Control Flow

Callers first use name predicates such as `is_vdso_map()` or `dso__is_vdso()` to identify vDSO mappings. Machine-level code can then find or create the corresponding DSO for a thread and later tear down cached vDSO state through `machine__exit_vdso()`.

## Dependencies

The file depends only on Linux integer types, libc string comparison, and `stdbool.h`; implementation lives outside this header.

## Integration Points

It connects perf map parsing, DSO lookup, and per-machine lifetime management for kernel-provided userspace vDSO images.

## Risks

The string comparisons are exact, so any mismatch in map naming or ABI-specific DSO names causes perf to miss special vDSO handling.

## Test and Build Signals

Build signals are clean compilation of perf objects including this header. Runtime signals include perf correctly resolving symbols from `[vdso]`, `[vdso32]`, and `[vdsox32]` mappings.
