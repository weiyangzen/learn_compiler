# Research: sources/linux/arch/arm/mm/cache-l2x0.c
## Purpose
This is the main ARM outer-cache controller driver for ARM L210/L220/L310 and several compatible derivatives and variants, including Aurora, Broadcom PL310 variants, and Tauros3. It discovers controller type, computes cache geometry, installs outer-cache function pointers, applies errata workarounds, parses DT configuration, and manages save/restore and optional PMU registration.

## Important APIs/Data Structures
- Core descriptor: `struct l2c_init_data`.
- Global state: `l2x0_base`, `l2x0_data`, `l2x0_lock`, `l2x0_way_mask`, `l2x0_size`, `sync_reg_offset`, `l2x0_saved_regs`.
- Generic entry points: `l2x0_init()` and `l2x0_of_init()`.
- Shared enable/disable helpers: `l2c_enable`, `l2c_disable`, `l2c_resume`, `l2c_save`, `l2c_configure`.
- Variant-specific backends: `l2c210_*`, `l2c220_*`, `l2c310_*`, `aurora_*`, `bcm_*`, `tauros3_*`.

## Control Flow
Initialization starts by reading `CACHE_ID`, choosing an `l2c_init_data` backend, optionally parsing DT overrides, computing associativity/way size/cache size, and copying the variant’s `outer_cache_fns`. Variant fixups can then patch these operations for errata or controller quirks. If the controller is disabled, the driver programs saved auxiliary/config registers, invalidates ways, synchronizes, enables the controller, and installs the resulting `outer_cache` callbacks globally. DT mode adds extensive parsing of cache geometry, latencies, PL310 prefetch/power options, Broadcom address remapping rules, Aurora write-policy/ECC, and special coherent/no-sync modes. Finally, it logs controller identity and hands the base to `l2x0_pmu_register()`.

## Dependencies
The file depends on Linux DT APIs, spinlocks, CPU hotplug, generic outer-cache infrastructure, CP15/AuxCR helpers, and hardware register definitions from `cache-l2x0.h`, `cache-aurora-l2.h`, and `cache-tauros3.h`. It also directly calls into the PMU helper file through `l2x0_pmu_register/suspend/resume`.

## Integration Points
`Makefile` builds it for `CONFIG_CACHE_L2X0`, and many platform DT compatibles feed into `l2x0_of_init()`. The main integration surface is the global `outer_cache` function table used by the rest of ARM cache/DMA code. It also integrates with resume paths, PL310 errata Kconfig toggles, and perf PMU registration.

## Risks
This file carries substantial complexity: variant dispatch, security/non-secure register writes, errata-specific maintenance substitutions, geometry parsing, and platform-specific address translation all affect coherency. Misparsed DT cache parameters or an incorrect erratum selection can silently compromise DMA/cache maintenance. The PL310/Aurora/Broadcom special cases are especially sensitive because they alter maintenance semantics rather than just configuration bits.

## Test/Build Signals
Build signal is `CONFIG_CACHE_L2X0`, plus DT-compatible matches at runtime for OF mode. Useful runtime signals are the controller identification logs, errata enable logs, prefetch/power-control logs, and correct operation of outer-cache maintenance, resume, and perf PMU registration. There are no self-tests; platform boot, DMA integrity, and secondary CPU/power-management behavior are the practical validation paths.
