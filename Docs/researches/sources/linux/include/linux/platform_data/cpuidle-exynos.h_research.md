# Research: sources/linux/include/linux/platform_data/cpuidle-exynos.h

## Purpose
Defines callback platform data for Samsung Exynos cpuidle AFTR and CPU powerdown flows.

## Important APIs/Data Structures
`struct cpuidle_exynos_data` contains callbacks for CPU0 AFTR entry, CPU1 powerdown, and pre/post AFTR hooks.

## Control Flow
The cpuidle driver invokes pre-entry hooks, enters AFTR or powers down CPU1 through callbacks, then invokes post-entry hooks when returning.

## Dependencies
No external includes are present.

## Integration Points
Connects Exynos cpuidle core logic with SoC-specific low-power entry and secondary CPU power management routines.

## Risks
Callback ordering is critical for low-power state correctness. Missing or wrong callbacks can hang idle entry or prevent CPU wakeup.

## Test/Build Signals
Build Exynos cpuidle support. Runtime tests should exercise AFTR entry/exit, CPU1 powerdown, wakeup interrupts, and repeated idle cycles.
