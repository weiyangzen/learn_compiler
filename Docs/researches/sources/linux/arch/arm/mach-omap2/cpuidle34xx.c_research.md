# Research: sources/linux/arch/arm/mach-omap2/cpuidle34xx.c

## Purpose
This file implements OMAP3 cpuidle support. It defines the available OMAP3 C-states, validates requested states against current policy and silicon errata, and programs OMAP3 powerdomains and clockdomains before entering idle.

## Important APIs/Data Structures
The central data structure is `struct omap3_idle_statedata`, containing MPU, CORE, and minimum PER power states plus flags. `omap3_idle_data[]` enumerates the power-state table. The exported init hook is `omap3_idle_init()`, and the file defines two `struct cpuidle_driver` instances, `omap3_idle_driver` and `omap3430_idle_driver`, with different latency and residency values.

## Control Flow
`omap3_enter_idle_bm()` is the high-level entry point used by all cpuidle states. It first checks CAM activity, chooses a safe or downgraded state with `next_valid_state()`, possibly raises the PER minimum state temporarily, and then calls `omap3_enter_idle()`. `omap3_enter_idle()` either denies clockdomain idle for the shallow state or programs next power states for MPU and CORE, enters CPU PM if MPU off is requested, executes `omap_sram_idle(true)`, and restores state afterward. `omap3_idle_init()` resolves the needed powerdomains and registers the appropriate cpuidle driver based on CPU type.

## Dependencies
It depends on the cpuidle and CPU PM frameworks, plus OMAP `powerdomain`, `clockdomain`, `pm`, `control`, `common`, and `soc` support. It also depends on globals such as `enable_off_mode` and PM erratum checks.

## Integration Points
This file plugs directly into the Linux cpuidle framework. It cooperates with OMAP powerdomain and clockdomain code to program idle states and with CPU PM notifiers to save or restore VFP context on MPU-off transitions.

## Risks
The interplay between CPU-specific state and device-domain state is explicitly called out in the file as a layering problem. The PER-domain workaround and CAM-domain restriction are policy-sensitive. There is also silicon-erratum handling for 3630 core-off restrictions, so regressions here may only appear on specific revisions or only in off-mode configurations.

## Test/Build Signals
The build signal is successful registration with the cpuidle framework. Runtime signals are stable entry and exit from the enumerated C-states, correct fallback when off mode is disabled or restricted, and absence of wakeup-loss issues when PER or CAM constraints apply.
