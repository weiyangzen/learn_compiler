# Research: sources/linux/arch/arm/mach-omap2/omap-mpuss-lowpower.c

## Purpose
Implements OMAP4/OMAP5 MPUSS low-power entry, CPU hotplug low-level suspend behavior, SAR scratchpad programming, and early CPU1 wake-address handling for dual-core Cortex-A9/A15 OMAP systems.

## Important APIs/Data Structures
- `struct omap4_cpu_pm_info` tracks per-CPU powerdomain and SAR scratchpad addresses.
- `struct cpu_pm_ops` abstracts finish-suspend, resume, SCU preparation, and hotplug restart hooks.
- Public routines:
- `int omap4_hotplug_cpu(unsigned int cpu, unsigned int power_state)`
- `u32 omap4_get_cpu1_ns_pa_addr(void)`
- `void __init omap4_mpuss_early_init(void)`
- `int __init omap4_mpuss_init(void)`
- Core low-power entry: `__cpuidle int omap4_enter_lowpower(...)`

## Control Flow
`omap4_mpuss_early_init()` runs very early to map SAR RAM, capture any previous CPU1 non-secure wake address, and overwrite it with the current kernel's secondary startup address so kexec and clockdomain wakeups do not jump into stale code. Later `omap4_mpuss_init()` resolves CPU and MPUSS powerdomains, clears previous power-state latches, fills SAR offsets, stores device type and L2 context, and selects low-level callbacks based on OMAP4 versus OMAP5/DRA7. Runtime low-power entry through `omap4_enter_lowpower()` validates the requested state, determines how much context will be lost, programs wakeup addresses and SCU/L2 save-state markers, then uses `cpu_suspend()` or direct WFI through `omap_pm_ops.finish_suspend`. `omap4_hotplug_cpu()` is a similar but simpler path for CPU offlining.

## Dependencies
- OMAP powerdomain/PRCM/PRM accessors from the various `prcm*_44xx.h`, `prm*.h`, and `pm.h` headers.
- SAR layout constants from `omap4-sar-layout.h`.
- Startup stubs from `omap-headsmp.S`.
- ARM cache, TLB, suspend, virtualization, and SCU support.
- Optional L2X0 context save support under `CONFIG_CACHE_L2X0`.

## Integration Points
- Works closely with `omap-smp.c` for secondary startup addresses and GIC erratum handling.
- Supplies state used by `omap-wakeupgen.c` SAR save/restore logic.
- Early init is triggered from `io.c` for OMAP4/5 families.
- Hotplug path is called from `omap-hotplug.c`.

## Risks
- This file is extremely order-sensitive: SAR mapping, startup address patching, and powerdomain init all have to happen before unrelated wakeups occur.
- Some states are intentionally unsupported or degraded by errata checks, and invalid requests return `-ENXIO` after warnings.
- Secure/non-secure device differences are encoded indirectly through SAR bits and downstream ROM behavior, making failures hardware-specific and difficult to simulate.

## Test/Build Signals
- Uses `__cpuidle`, `__init`, and explicit `WARN()`/`pr_err()` paths for unsupported silicon and missing powerdomains.
- Runtime correctness shows up as successful CPU idle, hotplug, suspend/resume, and kexec behavior on OMAP4/5 class hardware.
