# Research: sources/linux/arch/powerpc/sysdev/fsl_rcpm.c

## Purpose
Implements QorIQ Run Control/Power Management operations for RCPM v1 and v2 blocks, exposing CPU/platform power-state transitions, interrupt masking, IP power gating, and time-base freezing through the shared `qoriq_pm_ops` interface.

## Important APIs/Data Structures
Global state is `rcpm_v1_regs`, `rcpm_v2_regs`, and `fsl_supported_pm_modes`. Core helper families are `rcpm_v1_*` and `rcpm_v2_*` for IRQ mask/unmask, CPU enter/exit, CPU die, platform sleep, IP power, and time-base freeze. `qoriq_rcpm_v1_ops` and `qoriq_rcpm_v2_ops` are the exported operation tables selected by OF match data. Public init entry point: `fsl_rcpm_init()`.

## Control Flow
`fsl_rcpm_init()` finds the first matching RCPM node, maps its registers, defaults supported modes to sleep, and assigns `qoriq_pm_ops` to the matched ops table. Runtime callers then use those ops to mask wake sources, enter PH10/PH15/PH20/PH30 states, prepare offline CPUs, freeze/unfreeze the time base, or enter platform sleep/LPM20. v2 includes special handling for multi-threaded cores, where taking one thread offline may only stop that thread while both offline threads can move the core deeper.

## Dependencies
Depends on OF address mapping, Freescale GUTS and PM abstractions, PowerPC CPU-thread topology helpers, SMP state queries, and low-level MMIO access.

## Integration Points
Feeds the broader Freescale/QorIQ power-management framework through the global `qoriq_pm_ops` pointer and is invoked by CPU hotplug, suspend, and platform PM code.

## Risks
The state model differs materially between v1 and v2, especially around per-thread vs per-core semantics. Wrong mask bits or state transitions can strand CPUs offline or block wake events. Time-base freeze uses a static saved mask, so reentrancy assumptions matter.

## Test/Build Signals
Built under `CONFIG_FSL_CORENET_RCPM`. Runtime signals include successful OF mapping, non-null `qoriq_pm_ops`, and correct sleep/hotplug behavior. Timeout/error prints in platform-enter routines indicate broken power-state transitions.
