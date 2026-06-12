# Research: sources/llvm-project/libc/src/__support/OSUtil/linux/auxv.h

## Purpose
Provides Linux auxiliary vector access, with CRT-provided initialization and a syscall/procfs fallback.

## Important APIs/Data Structures
The `auxv` namespace defines `Entry`, `Vector`, `Vector::Iterator`, `Vector::initialize_unsafe`, `Vector::fallback_initialize_unsync`, and `get(unsigned long type)`.

## Control Flow
`Vector` initially points to an `AT_NULL` sentinel. CRT can call `initialize_unsafe` with the real auxv. Otherwise `get_entries` uses `callonce` to allocate a fallback array with `mmap`, tries `prctl(PR_GET_AUXV)` when available, then falls back to reading `/proc/self/auxv`; on hard failure it unmaps and keeps the sentinel. `get` iterates until it finds the requested type.

## Dependencies
It depends on fcntl/sys_auxv/sys_mman macros, Linux mmap wrapper, generic syscall support, common macros, callonce, Linux param/prctl headers, and syscall numbers.

## Integration Points
Linux vDSO, hardware capability, page-size, and platform discovery code can query auxv through this API.

## Risks
Fallback allocation is intentionally never unmapped on success. The fallback has a fixed 64-entry capacity and may truncate unusually large auxv data. `/proc/self/auxv` may be unavailable. `Iterator` equality compares entry types rather than addresses, which relies on `AT_NULL` termination semantics.

## Test/Build Signals
Tests should cover CRT initialization, fallback via `PR_GET_AUXV`, fallback via `/proc/self/auxv`, mmap/open/read failure paths, `AT_NULL` iteration termination, and lookup misses.
