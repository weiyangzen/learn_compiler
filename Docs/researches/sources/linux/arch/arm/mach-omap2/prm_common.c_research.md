# Research: sources/linux/arch/arm/mach-omap2/prm_common.c

## Purpose
This file is the generic PRM core for OMAP2+. It owns the global PRM base, feature flags, per-SoC callback registration, common reset/hard-reset/VP wrappers, device-tree-based base initialization, clock-provider initialization, and the PRCM chained interrupt framework.

## Important APIs/data structures
- Global state: `prm_base`, `prm_features`, `prm_reboot_mode`, `prcm_irq_chips`, `prcm_irq_setup`, and `prm_ll_data`.
- Chained IRQ entrypoints: `omap_prcm_register_chain_handler()`, `omap_prcm_irq_prepare()`, and `omap_prcm_irq_complete()`.
- Generic PRM wrappers: `omap_prm_assert_hardreset()`, `omap_prm_deassert_hardreset()`, `omap_prm_is_hardreset_asserted()`, `omap_prm_reset_system()`, `omap_prm_clear_mod_irqs()`, `omap_prm_vp_check_txdone()`, and `omap_prm_vp_clear_txdone()`.
- Backend lifecycle: `prm_register()` and `prm_unregister()`.
- Boot flows: `omap2_prm_base_init()`, `omap2_prcm_base_init()`, `omap_prcm_init()`, and `prm_late_init()`.

## Control flow
Boot starts with `omap2_prcm_base_init()`, which maps DT-matched PRM resources via `omap2_prm_base_init()` and then initializes CM base mappings. `omap2_prm_base_init()` iterates the PRCM DT match table, maps each resource, populates `prm_base` for PRM entries, records the device node in `omap_prcm_init_data`, and invokes SoC-specific init callbacks. Later, `omap_prcm_init()` iterates the same DT nodes to initialize TI clock providers and then calls `omap_cm_init()`. After subsystem init, `prm_late_init()` delegates optional IRQ-chain setup or other finishing work to the registered SoC backend.

At runtime, PRCM interrupts enter `omap_prcm_irq_handler()`, which optionally masks interrupts during suspend, repeatedly reads pending bits through SoC callbacks, splits priority events from normal events, dispatches child IRQs, acknowledges the parent IRQ, unmasks it, and executes an OCP barrier. Generic reset/VP/context-loss helpers are thin dispatchers through `prm_ll_data`.

## Dependencies
- Depends on Linux IRQ, OF, slab, clock-provider, and TI clock infrastructure headers.
- Includes all per-family PRM headers plus `common.h`, `clock.h`, `cm.h`, and `control.h`.

## Integration points
- Every SoC-specific PRM backend registers a `struct prm_ll_data` here.
- Clock provider setup depends on the `struct omap_prcm_init_data` tables assembled in this file.
- PRCM wakeup handling integrates with generic IRQ chips and `omap_pcs_legacy_init()` for the special `io` event.

## Risks
- The file is the central fan-in for all families; backend registration mistakes or DT mismatches can disable all PRM functionality.
- The chained IRQ framework assumes SoC callbacks provide coherent read/ack/mask semantics and sufficient OCP barriers.
- `omap_prm_reset_system()` never returns; a backend reset failure would leave the CPU in an infinite relax/WFE loop.

## Test/build signals
- Strong compile-time signal from broad inclusion and linkage with all PRM backends.
- Runtime signal through successful DT mapping, clock-provider init, PRCM IRQ delivery, reset dispatch, and late-init backend registration.
