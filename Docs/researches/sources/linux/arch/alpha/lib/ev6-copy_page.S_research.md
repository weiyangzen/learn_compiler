# Research: sources/linux/arch/alpha/lib/ev6-copy_page.S

## Purpose
Implements an EV6-optimized `copy_page`, using aggressive prefetching, write hints, and fetch pacing to avoid EV6 store-queue and cache-index hazards.

## Important APIs/Data Structures
- Exported symbol: `copy_page`.
- Two-phase loop structure: a main prefetching/write-hint loop and a final cleanup loop.
- Uses `wh64` and speculative read prefetches via `ldl $31,...`.

## Control Flow
The routine primes several destination write-hint addresses and source read prefetches, then enters a long main loop that copies 64-byte chunks while carefully spacing instructions to avoid EV6 resource overflows. After most of the page is copied, it prefetches the final cache lines and completes with a simpler non-prefetch cleanup loop.

## Dependencies
- Linux export support.
- EV6-specific memory-system behavior and instruction set.

## Integration Points
- Overrides generic `copy_page` when EV6 support is selected.
- Used by MM page-copy operations.

## Risks
- The implementation is explicitly microarchitecture-tuned; "cleanup" edits can easily reduce performance or reintroduce hardware traps.
- Assumes aligned page copying and specific EV6 cache behavior.

## Test/Build Signals
- Build selects this variant only for EV6 targets.
- Runtime evidence is correct page copies and improved throughput on EV6 hardware.
