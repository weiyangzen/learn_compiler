# Research: sources/linux/arch/s390/mm/page-states.c

## Purpose
Provides s390 guest-page-hinting hooks that mark freed pages unused and newly allocated pages stable when Collaborative Memory Management Assist (CMMA) is active.

## Important APIs/Data Structures
- Global `cmma_flag`: boot-preserved/exported mode selector.
- `arch_free_page()`: marks pages unused on free.
- `arch_alloc_page()`: marks pages stable on allocation, using DAT or NODAT flavor depending on `cmma_flag`.
- Underlying helpers `__set_page_unused()`, `__set_page_stable_dat()`, and `__set_page_stable_nodat()` are architecture primitives invoked from here.

## Control Flow
The generic page allocator calls `arch_alloc_page()` and `arch_free_page()` as pages move between allocated and free states. Each hook immediately returns if CMMA is disabled. Otherwise, free transitions mark the entire order-sized range unused, while alloc transitions mark it stable using the lighter DAT-aware or stronger NODAT path depending on the configured CMMA mode.

## Dependencies
- Generic page allocator hooks from Linux MM.
- s390 CMMA page-state instructions declared in `asm/page.h` / `asm/page-states.h`.

## Integration Points
- Sits directly on the allocator fast path for guest hinting.
- Exported `cmma_flag` allows other arch code to observe or configure the chosen mode.

## Risks
- Because this runs on page allocation/free paths, any extra cost or incorrect range calculation directly affects allocator behavior.
- The semantic difference between DAT and NODAT stabilization is hidden behind a numeric mode flag; callers depend on that contract staying stable.

## Test/Build Signals
- Runtime effect exists only when `cmma_flag` is set.
- The file is small and tightly scoped; most validation is performance/behavioral in virtualized guest environments rather than via unit tests.
