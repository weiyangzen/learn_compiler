# Research: sources/linux/arch/arm/mach-omap2/omap-headsmp.S

## Purpose
Provides the low-level assembly entry points used when secondary OMAP4/OMAP5 CPUs leave ROM/holding loops and transition into the generic ARM secondary CPU startup path.

## Important APIs/Data Structures
- Entry symbols:
- `omap_secondary_startup`
- `omap5_secondary_startup`
- `omap5_secondary_hyp_startup`
- `omap4_secondary_startup`
- `omap4460_secondary_startup`
- Constants:
- `AUX_CORE_BOOT0_PA`
- `API_HYP_ENTRY`
- `OMAP44XX_GIC_DIST_BASE` from `omap44xx.h`

## Control Flow
`omap_secondary_startup` either branches to generic `secondary_startup` under SMP or loops in `wfi` otherwise. OMAP5 and OMAP4 specific entries poll AuxCoreBoot0 until the ROM release value matches the current CPU ID, then branch into the common entry. The HYP variant first invokes ROM secure monitor service `0x102` to enable HYP mode. The OMAP4460 path additionally re-enables the GIC distributor to work around the ROM boot erratum involving Cortex-A9 GIC banked control semantics.

## Dependencies
- ARM assembly environment with SMC support.
- Generic ARM `secondary_startup`.
- AuxCoreBoot register programming performed by `omap-smp.c` and secure-monitor helpers in `omap-smc.S`.

## Integration Points
- `omap-smp.c` selects these symbols as `startup_addr` for different SoCs and writes their physical addresses into AuxCoreBoot1 or SAR scratch space.
- `omap-mpuss-lowpower.c` also refers to these startup stubs for hotplug and resume routing.

## Risks
- This code executes before normal kernel services are available; any mismatch in register semantics or startup address programming leads to hard hangs.
- The OMAP4460 erratum workaround is embedded directly in the wake path, so changes to GIC behavior must preserve that sequencing.

## Test/Build Signals
- Assembly symbols are consumed by C code via function-pointer addresses, so link success is a direct build signal.
- Runtime validation comes from successful CPU1 bring-up, hotplug, and resume on affected SoCs.
