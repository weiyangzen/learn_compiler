# Research: sources/linux/arch/m68k/mm/cache.c

## Purpose
This file implements instruction-cache flushing helpers for m68k MMU systems, including slow virtual-to-physical translation for 68040/68060 cache push operations.

## Important APIs/Data Structures
Important functions are the private `virt_to_phys_slow()` and the public `flush_icache_user_range()`, `flush_icache_range()`, and `flush_icache_user_page()`. `flush_icache_range()` is exported with `EXPORT_SYMBOL`. The code relies on CPU-family feature macros such as `CPU_IS_040`, `CPU_IS_060`, and `CPU_IS_COLDFIRE`.

## Control Flow
`virt_to_phys_slow()` chooses a translation strategy by CPU type: 68060 uses `plpar` wrapped in a fixup table so translation failures turn into zero, while 68040 uses `ptestr` and `mmusr` to reconstruct the physical address when the page is present. `flush_icache_user_range()` then selects one of three flush strategies: ColdFire set-based flushing, 040/060 page-wise `cpushp %bc` using the translated physical address, or legacy CACR-based global I-cache invalidation. `flush_icache_range()` temporarily switches function codes to supervisor/user data around the user-range helper, and `flush_icache_user_page()` mirrors the same CPU-family split for a single page.

## Dependencies
Dependencies are cache-flush macros from `<asm/cacheflush.h>`, trap/access-fixup infrastructure for the 68060 exception table, page and function-code helpers, and CPU feature detection macros from the m68k architecture layer.

## Integration Points
This file provides the architecture cache-maintenance hooks used by executable page updates, module loading, and any code path that needs instruction cache coherency after writing code or text mappings. Other subsystems can also call the exported `flush_icache_range()`.

## Risks
The implementation is highly CPU-specific and depends on privileged instructions plus precise exception-fixup behavior. A broken translation or wrong function-code context could flush the wrong physical page or fault in kernel mode. The fallback CACR path is coarse-grained and may mask performance issues compared with the page-granular 040/060 behavior.

## Test/Build Signals
Build signal: successful assembly of the inline privileged instructions and export of `flush_icache_range`. Runtime signals include correct self-modifying-code/module behavior and absence of cache coherency bugs on 040, 060, and ColdFire systems.
