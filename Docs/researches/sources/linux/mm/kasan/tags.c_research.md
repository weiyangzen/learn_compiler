# Research: sources/linux/mm/kasan/tags.c

## Purpose
`tags.c` implements common tag-based KASAN stack-trace collection. It parses stacktrace boot options, allocates the stack ring, and records allocation/free stack tracks used later by tag-based report classification.

## Important APIs and Data Structures
- Boot parameters: `kasan.stacktrace=off|on` and `kasan.stack_ring_size=<entries>`.
- Static key: `kasan_flag_stacktrace` controls whether stack collection is enabled.
- Global ring: `struct kasan_stack_ring stack_ring` with `lock`, `pos`, `size`, and `entries`.
- Public APIs: `kasan_init_tags()`, `kasan_save_alloc_info()`, and `kasan_save_free_info()`.
- Busy sentinel: `STACK_RING_BUSY_PTR` marks ring slots being updated.

## Control Flow
`kasan_init_tags()` applies the stacktrace boot override, allocates a default-sized or user-sized ring from memblock if stack collection is enabled, and disables the static key if allocation fails. Allocation/free paths call `save_stack_info()`, which saves a stack depot handle, takes the ring read lock, reserves the next slot with an atomic position increment and `try_cmpxchg()` against the busy sentinel, writes object size, track metadata, free/alloc flag, and tagged pointer, then drops the lock and releases the overwritten stack depot handle.

## Dependencies
This file depends on memblock allocation during early boot, static branches, atomic64 ring positions, stack depot reference management, slab cache object sizes, KASAN track helpers, and the report-side stack-ring scanner in `report_tags.c`.

## Integration Points
- Software-tag KASAN initializes this code through `kasan_init_sw_tags()`.
- Hardware tag-based KASAN also relies on the same common tag stack-ring infrastructure.
- Slab allocation/free hooks call `kasan_save_alloc_info()` and `kasan_save_free_info()`.
- Reports use the ring to recover allocation/free stack traces and infer use-after-free versus out-of-bounds.

## Risks
- Ring entries are lossy and overwritten; diagnostics must remain best-effort.
- The busy-slot retry loop depends on pointer writes and compare-exchange ordering to avoid readers seeing partially initialized entries.
- Stack depot handles must be put after replacement; missing puts would leak depot references, while premature puts would corrupt report stacks.
- Very small stack rings or disabled stacktrace mode reduce tag-based report classification quality.

## Test/Build Signals
- Build with tag-based KASAN and stack depot support.
- Boot-parameter tests should verify `kasan.stacktrace` and `kasan.stack_ring_size` effects.
- Stress tests should allocate/free concurrently and confirm reports remain well-formed despite ring overwrites and busy-slot retries.
