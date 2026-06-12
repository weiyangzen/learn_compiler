# Research: sources/linux/arch/hexagon/mm/cache.c

## Purpose
This file implements Hexagon cache-maintenance routines for data and instruction caches. It supplies the architecture hooks generic MM and DMA code need to keep executable and DMA-visible memory coherent.

## Important APIs/Data Structures
Key functions are `flush_dcache_range()`, `flush_icache_range()`, `hexagon_clean_dcache_range()`, `hexagon_inv_dcache_range()`, `flush_cache_all_hexagon()`, and `copy_to_user_page()`. The local `spanlines(start, end)` macro helps determine cache-line coverage for a range operation.

## Control Flow
Each flush routine computes the relevant line span and issues the appropriate cache operation over the range. `copy_to_user_page()` combines the copy action with an instruction-cache flush so newly written executable user pages become coherent before execution.

## Dependencies
The file depends on generic MM headers plus `asm/cacheflush.h` and `asm/hexagon_vm.h`. VM cache primitives or architecture cache instructions underpin the actual maintenance actions.

## Integration Points
`kernel/dma.c` calls these routines for DMA sync, `signal.c` depends on cache coherency around user-visible trampolines or frames, and generic MM uses `copy_to_user_page()` when writing user mappings. The functions are part of the architecture cacheflush contract.

## Risks
Cache-maintenance bugs produce stale instruction execution or device-visible stale data, which are both severe and often intermittent. Range calculation errors are particularly risky because they can leave only part of a buffer coherent.

## Test/Build Signals
The file is always built in the Hexagon MM set. Runtime signals include correct DMA behavior, successful execution of freshly written code pages, and absence of stale-data anomalies after cache-sensitive operations.
