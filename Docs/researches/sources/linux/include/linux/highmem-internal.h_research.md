# Research: sources/linux/include/linux/highmem-internal.h

## Purpose
This header provides the internal implementation layer for highmem mapping APIs, splitting behavior between `CONFIG_HIGHMEM`, `CONFIG_KMAP_LOCAL`, and direct-map systems.

## Important APIs/Data Structures
It declares local kmap primitives, fork/schedule hooks, global highmem mapping functions, high page counters, and inline implementations of `kmap`, `kunmap`, `kmap_local_page`, `kmap_local_folio`, `kmap_atomic`, `__kunmap_atomic`, and `is_kmap_addr`.

## Control Flow
For highmem pages, `kmap` may sleep and allocate a global mapping; `kmap_local_*` creates stack-ordered local mappings; atomic wrappers disable page faults and preemption or migration. Without highmem, functions collapse to direct page addresses with optional cache flushes.

## Dependencies
It depends on architecture highmem hooks, page/folio helpers, preemption/migration controls, pagefault controls, and fixmap address definitions.

## Integration Points
`linux/highmem.h` includes this file, and memory-management, filesystem, and block code use the resulting map/unmap primitives.

## Risks
Unmapping local mappings out of order, sleeping in atomic mappings, or relying on incidental preemption/migration side effects can break on highmem or PREEMPT_RT systems. Architecture overrides must remain compatible.

## Test/Build Signals
Build highmem and non-highmem architectures, with `CONFIG_KMAP_LOCAL` and PREEMPT_RT variants. Stress tests should copy, zero, and map highmem pages under preemption, interrupts, fork, and scheduler transitions.
