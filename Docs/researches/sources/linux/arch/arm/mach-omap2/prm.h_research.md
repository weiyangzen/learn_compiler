# Research: sources/linux/arch/arm/mach-omap2/prm.h

## Purpose
This header defines the generic PRM interface shared by all supported OMAP families. It standardizes reset-source IDs, feature flags, common power-state masks, and the per-SoC callback table used by `prm_common.c`.

## Important APIs/data structures
- Global state: `prm_base`, `prm_features`, and `prm_reboot_mode`.
- `struct prm_reset_src_map` translates SoC-specific reset status bits into standardized reset-source IDs.
- `struct prm_ll_data` is the core dispatch table for SoC-specific reset, context-loss, IRQ-clear, VP, and late-init operations.
- Public APIs include `prm_register()`, `prm_unregister()`, `omap_prm_assert_hardreset()`, `omap_prm_deassert_hardreset()`, `omap_prm_reset_system()`, `omap_prm_clear_mod_irqs()`, and VP helpers.

## Control flow
SoC-specific PRM implementations fill a static `struct prm_ll_data` and register it with `prm_register()`. Generic callers then route hard-reset, reset-system, context-loss, IRQ-clear, and VP queries through the dispatch table in `prm_common.c`.

## Dependencies
- Includes `prcm-common.h`.
- Consumed by `prm_common.c`, all SoC-specific PRM implementations, and higher-level PM code.

## Integration points
- `prm_common.c` owns the actual registration and dispatch.
- SoC implementations in `prm2xxx.c`, `prm3xxx.c`, `prm33xx.c`, and `prm44xx.c` populate `struct prm_ll_data` defined here.

## Risks
- The common interface mixes modern and deprecated context-loss APIs; older call patterns remain possible.
- If a backend omits a callback, generic wrappers warn and may return `-EINVAL` or default values.

## Test/build signals
- Compile-time signal: the header is central to every PRM backend.
- Runtime signal: successful backend registration plus correct dispatch for resets, PRCM IRQ cleanup, and VP events.
