# Research: sources/linux/arch/arm/mach-omap2/powerdomain.c

## Purpose
Implements the generic mach-omap2 powerdomain framework: registration, lookup, iteration, state transitions, bookkeeping, context save/restore hooks, and the public API used by OMAP PM code.

## Important APIs/Data Structures
- Global registry: `pwrdm_list` of `struct powerdomain`.
- Architecture dispatch: `static struct pwrdm_ops *arch_pwrdm`.
- Public APIs include `pwrdm_register_platform_funcs()`, `pwrdm_register_pwrdms()`, `pwrdm_complete_init()`, `pwrdm_lookup()`, `pwrdm_for_each()`, `pwrdm_add_clkdm()`, `pwrdm_set_next_pwrst()`, `pwrdm_set_logic_retst()`, `pwrdm_*read*()` accessors, `pwrdm_pre_transition()`, `pwrdm_post_transition()`, `pwrdm_get_valid_lp_state()`, and `omap_set_pwrdm_state()`.
- Internal bookkeeping helpers `_pwrdm_register()`, `_pwrdm_state_switch()`, and `_update_logic_membank_counters()` maintain runtime state counters and timing.

## Control Flow
- SoC-specific data files first register `pwrdm_ops`, then one or more powerdomain arrays, then call `pwrdm_complete_init()`.
- Registration validates uniqueness, resolves voltage-domain pointers when required, initializes locks and counters, and snapshots current hardware state.
- Transition helpers clear previous-state registers before suspend/idle transitions and reconcile actual versus requested states afterwards, including trace events and debug timer updates.
- `omap_set_pwrdm_state()` is the main active transition path: it validates the requested state, chooses whether to force-wakeup or use low-power-state change support, programs the target state, and restores clockdomain idle policy afterwards.
- On AM43xx, `pwrdm_complete_init()` also registers a CPU PM notifier to save and restore powerdomain context around cluster PM events when off mode is enabled.

## Dependencies
- Depends on clockdomain, voltage-domain, PRCM/CM/PRM backends, debug timing hooks in `pm-debug.c`, and tracing infrastructure.
- Architecture-specific low-level register access is entirely delegated through `struct pwrdm_ops`.

## Integration Points
- Central service layer consumed by `pm34xx.c`, `pm44xx.c`, `pm33xx-core.c`, and all SoC-specific `powerdomains*.c` data files.
- Exposes the runtime abstraction that lets higher-level PM code manipulate domains without hardcoding register operations.

## Risks
- This is a core PM subsystem: wrong behavior can break idle, suspend, or resume across all supported OMAP variants.
- The framework mixes generic logic with architecture callbacks, so bugs can arise at the boundary if a `pwrdm_ops` implementation is incomplete.
- Some paths degrade unsupported state requests to the nearest lower supported state instead of failing hard, which is convenient but can hide policy mistakes.

## Test/Build Signals
- Build signal is successful compilation and linkage with all selected OMAP PM backends.
- Runtime signals include correct powerdomain registration, accurate state/timer accounting, stable suspend transitions, and absence of transition timeout logs.
