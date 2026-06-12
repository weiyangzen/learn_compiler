# Research: sources/linux/tools/lib/slab.c

## Purpose
Provides a small userspace shim for kernel-style `kmalloc`, `kfree`, and `kmalloc_array` APIs using libc allocation.

## Important APIs/Data Structures
Globals `kmalloc_nr_allocated` and `kmalloc_verbose` track allocation count and optional logging. `kmalloc()` wraps `malloc()`, `kfree()` wraps `free()`, and `kmalloc_array()` wraps `calloc()`.

## Control Flow
Allocation functions reject requests lacking `__GFP_DIRECT_RECLAIM`, allocate memory, increment the atomic allocation counter, optionally print diagnostics, and zero memory when requested. `kfree()` ignores NULL, decrements the counter, optionally logs, and frees.

## Dependencies
Includes libc headers plus `urcu/uatomic.h`, `linux/slab.h`, `linux/gfp.h`, and `malloc.h`.

## Integration Points
Used by userspace tools that share kernel-like allocation code paths or headers. The GFP gate approximates kernel allocation constraints in a minimal way.

## Risks
`kmalloc()` calls `memset(ret, 0, size)` without checking `ret` when `__GFP_ZERO` is set, so allocation failure can dereference NULL. `kmalloc_array()` does not guard `n * size` overflow for the second memset. The counter increments even if allocation returns NULL.

## Test/Build Signals
Tests should cover GFP rejection, zeroing, NULL frees, allocation-count balance, verbose logging, and allocation-failure behavior. Build needs liburcu headers for `uatomic`.
