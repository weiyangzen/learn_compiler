# Research: sources/linux/arch/arm/mach-omap2/omap-smp.c

## Purpose
Implements OMAP4/OMAP5/DRA7 SMP bring-up logic: core counting, SCU enablement, secondary CPU release, startup-address programming, CPU1 reset heuristics, and several errata/security workarounds.

## Important APIs/Data Structures
- `struct omap_smp_config` captures CPU1 reset register, SCU base, wakeupgen base, and startup entry.
- Public helpers: `void __iomem *omap4_get_scu_base(void)`.
- Internal callbacks used by `struct smp_operations omap4_smp_ops`:
- `omap4_smp_init_cpus`
- `omap4_smp_prepare_cpus`
- `omap4_secondary_init`
- `omap4_boot_secondary`
- Optional hotplug hooks from `omap-hotplug.c`

## Control Flow
At boot, `omap4_smp_init_cpus()` identifies the CPU class from CPUID, derives core count from the SCU on Cortex-A9 or hard-codes two cores on Cortex-A15, and marks possible CPUs. Later `omap4_smp_prepare_cpus()` selects a per-SoC config, maps CPU1 reset control, optionally applies OMAP5 HYP/erratum handling, enables the SCU, may reset CPU1 if stale startup pointers are detected, and writes the physical secondary startup address into AuxCoreBoot1 through secure APIs or direct MMIO. When Linux wants CPU1 online, `omap4_boot_secondary()` updates AuxCoreBoot0 release bits, forces CPU1 powerdomain wakeup when needed, works around ROM/GIC errata, and sends a wakeup IPI. Once the secondary core is alive, `omap4_secondary_init()` performs secure ACTRL/SMP enablement or timer/ACR setup on newer parts.

## Dependencies
- Wakeupgen accessors, secure-monitor helpers, CPUID/SCU support, GIC helpers, PM errata macros, powerdomain/clockdomain services, and startup assembly symbols from `omap-headsmp.S`.

## Integration Points
- Central coordinator for `omap-hotplug.c`, `omap-mpuss-lowpower.c`, and `omap4-common.c`.
- Uses `omap_secure_apis_support()` from wakeupgen to decide secure versus raw AuxCoreBoot access.
- Registers itself through `omap4_smp_ops` for the ARM SMP core.

## Risks
- Uses stale-address heuristics to decide when CPU1 must be reset; if the heuristic is wrong, boot or resume can fail nondeterministically.
- Multiple hardware/firmware errata are embedded directly in the bring-up path.
- Correct operation depends on wakeupgen, SAR, and low-power code having already established compatible state.

## Test/Build Signals
- Runtime warnings for unknown SoCs, CPU count clipping, and stale parked CPU1 state give limited bring-up diagnostics.
- Build coverage depends on `CONFIG_SMP` and optional branch-predictor / errata config knobs.
