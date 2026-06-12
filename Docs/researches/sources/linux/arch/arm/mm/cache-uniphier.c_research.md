# Research: sources/linux/arch/arm/mm/cache-uniphier.c
## Purpose
This file implements the Socionext UniPhier outer/system-cache driver. It manages one or more cache levels discovered from DT, queues range/all maintenance requests into the hardware operation engine, and exposes the result through the global `outer_cache` callbacks.

## Important APIs/Data Structures
- Per-level descriptor: `struct uniphier_cache_data`.
- Global hierarchy list: `uniphier_cache_list`.
- Core helpers: `__uniphier_cache_sync`, `__uniphier_cache_maint_common`, `__uniphier_cache_maint_range`, `__uniphier_cache_enable`.
- Public outer-cache hooks: `uniphier_cache_{inv,clean,flush}_range`, `uniphier_cache_flush_all`, `uniphier_cache_disable`, `uniphier_cache_sync`.
- Init path: `__uniphier_cache_init`, `uniphier_cache_init`.

## Control Flow
Initialization searches DT for a level-2 UniPhier cache node, recursively initializes that level and any subsequent cache levels, validates `cache-level`, `cache-unified`, line size, set count, and cache size, maps multiple MMIO regions, derives active-way masks and range-operation size limits, and appends each level to a global list. Runtime maintenance walks the list and, per level, enqueues either range or all-cache operations into the hardware queue while disabling local IRQs around the queue-registration sequence. Completion is polled via status registers, then an explicit sync primitive drains buffers. Enable/disable paths invalidate before enabling and flush after disabling, traversing levels in top-down or reverse order as appropriate.

## Dependencies
It depends on DT cache-node helpers, MMIO accessors, CPU enumeration, linked-list infrastructure, and the global ARM `outer_cache` interface. Hardware register layout comes from `<asm/hardware/cache-uniphier.h>`.

## Integration Points
`Makefile` builds it for `CONFIG_CACHE_UNIPHIER`. `uniphier_cache_init()` installs the global `outer_cache` methods, so DMA and coherency code elsewhere in ARM uses this driver once a UniPhier system cache is present.

## Risks
The queue-registration protocol is concurrency-sensitive: it relies on hardware arbitration plus local IRQ masking rather than a software spinlock. DT metadata is also critical; invalid line size, set count, or cache size causes init failure. Because L2 failure is fatal but deeper-level failures are tolerated, partial hierarchy bring-up is an intended but subtle behavior.

## Test/Build Signals
Build signal is `CONFIG_CACHE_UNIPHIER`. Runtime signals include init errors tagged with cache level, successful `enabled outer cache` logging, and correct maintenance behavior across all discovered levels. There are no dedicated tests; validation is mainly through successful boot and coherency under DMA/workload stress.
