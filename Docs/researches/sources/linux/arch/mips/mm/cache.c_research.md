# Research: sources/linux/arch/mips/mm/cache.c

## Purpose
This file is the generic MIPS cache-management front end that owns the global cache-operation dispatch table and the architecture-specific cacheflush syscall semantics.

## Important APIs/Data Structures
Important APIs and data structures are the global function pointers such as `flush_cache_all`, `flush_cache_mm`, `flush_cache_range`, `flush_cache_page`, `flush_icache_range`, `flush_data_cache_page`, `__flush_kernel_vmap_range`, and the optional DMA cache hooks. It also provides exported helpers like `__flush_dcache_folio_pages()`, `__flush_anon_page()`, `__update_cache()`, and the architecture-specific protection map setup via `setup_protection_map()`.

## Control Flow
At boot `cpu_cache_init()` selects the correct backend (`r3k`, `r4k`, or Octeon) and then builds the architecture page-protection map. At runtime the file either dispatches through those installed hooks or performs generic folio/page-table logic: it decides when a folio can defer D-cache flushing, updates instruction/data cache state as PTEs become visible, and implements `cacheflush(2)` by validating user range access then calling the current user-I-cache flush hook.

## Dependencies
It depends on the backend cache initializers, Linux MM folio/page APIs, page-table macros, and MIPS cache-feature predicates. Visible compile-time dependencies include `<linux/fs.h>`, `<linux/fcntl.h>`, `<linux/kernel.h>`, `<linux/linkage.h>`, `<linux/export.h>`, `<linux/sched.h>`, `<linux/syscalls.h>`, `<linux/mm.h>`, ....

## Integration Points
This file is the central integration layer between the rest of the kernel MM code and the backend-specific cache implementations in `c-r3k.c`, `c-r4k.c`, and `c-octeon.c`. It also interfaces with folio state, page tables, and exported symbols used by other MIPS subsystems.

## Risks
The risks are architectural mismatch and dirty-state bookkeeping. If backend function pointers are installed incorrectly, or if folio aliasing/dirty tracking is wrong, executable mappings can observe stale instructions or data can be silently incoherent across aliases and DMA boundaries.

## Test/Build Signals
Build signals are successful linkage of the global cache hook symbols and correct backend selection during `cpu_cache_init()`. Runtime signals include a working `cacheflush(2)` syscall, proper executable-page synchronization, and correct folio dirty-state transitions around mapping and DMA activity.
