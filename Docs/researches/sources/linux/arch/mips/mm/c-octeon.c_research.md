# Research: sources/linux/arch/mips/mm/c-octeon.c

## Purpose
This file is the Cavium Octeon-specific cache-management backend for the MIPS memory-management subsystem.

## Important APIs/Data Structures
Important APIs are `octeon_cache_init()`, the exported `cache_err_dcache` array, the notifier registration helpers `register_co_cache_error_notifier()` / `unregister_co_cache_error_notifier()`, the various flush callbacks installed into the global cache-operation table, and the recoverable/non-recoverable cache error entry points called from `cex-oct.S`.

## Control Flow
Initialization probes cache geometry from CP0 config registers in `probe_octeon()`, prints the discovered cache topology, synthesizes clear/copy page handlers via `build_clear_page()` and `build_copy_page()`, then installs Octeon-specific flush callbacks. Most flush paths reduce to local or all-core I-cache synchronization because Octeon treats D-cache/TLB interactions much like a physically tagged cache, while cache-error handling routes through a notifier chain and escalates to panic for unhandled nested cases.

## Dependencies
It depends on Octeon CPU/SoC headers, the generic cache-operation globals, the page-code generator in `page.c`, and the cache-error exception vector installed from `cex-oct.S`. Visible compile-time dependencies include `<linux/export.h>`, `<linux/kernel.h>`, `<linux/sched.h>`, `<linux/smp.h>`, `<linux/mm.h>`, `<linux/bitops.h>`, `<linux/cpu.h>`, `<linux/io.h>`, ....

## Integration Points
This backend is selected by `CONFIG_CPU_CAVIUM_OCTEON`, plugs function pointers into the generic cache layer in `cache.c`, consumes the exception vector from `cex-oct.S`, and relies on Octeon-specific SMP/IPI helpers and CP0 cache-error register accessors.

## Risks
The main risks are CPU-family assumptions and error-path fragility. `octeon_flush_kernel_vmap_range()` is a hard `BUG()`, nested cache exceptions panic, and the backend assumes Octeon's hardware coherency properties remain valid across all supported revisions.

## Test/Build Signals
Build signals are selection through `arch/mips/mm/Makefile` and successful linkage against Octeon platform headers. Runtime signals are cache-topology boot logs, correct cross-core I-cache invalidation for executable mappings, and correct cache-error notifier behavior on Octeon systems.
