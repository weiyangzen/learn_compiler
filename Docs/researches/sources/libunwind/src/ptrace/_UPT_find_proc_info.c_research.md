# Research: sources/libunwind/src/ptrace/_UPT_find_proc_info.c

## Purpose
Looks up unwind procedure information for a traced process IP. It discovers the relevant remote ELF image, refreshes unwind-table caches, and searches those caches to populate `unw_proc_info_t`.

## Important APIs/Data Structures
Important APIs are internal `get_unwind_info(...)` and exported `_UPT_find_proc_info(...)`. Key structures are `struct UPT_info`, `struct elf_dyn_info`, and `unw_proc_info_t`.

## Control Flow
`get_unwind_info()` first checks whether the IP is already covered by cached tables, otherwise invalidates the cache, locates the relevant ELF mapping, and asks target-dependent helpers to build new unwind-table descriptors. `_UPT_find_proc_info()` then searches kernel, cache, debug, and ARM-specific unwind tables in order and may clone kernel unwind info into heap memory so `_UPT_put_unwind_info()` can free it uniformly.

## Dependencies
Depends on ELF/mmap headers, `_UPT_internal.h`, private ELF helpers, and target-dependent image/table search functions.

## Integration Points
Main integration point between ptrace-backed address spaces and libunwind’s generic procedure-info search.

## Risks
Risks include stale-cache edge cases, dynamic-code corner cases called out in comments, and failure modes that collapse to `-UNW_ENOINFO`.

## Test/Build Signals
Build signal is successful compilation across target-specific branches. Runtime signal requires remote unwinding over binaries whose unwind data lives in cache and debug sections, including awkward mapping layouts.
