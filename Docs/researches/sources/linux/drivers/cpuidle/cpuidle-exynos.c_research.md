# Research: sources/linux/drivers/cpuidle/cpuidle-exynos.c

## Purpose
This Exynos cpuidle driver supports both simple single-CPU AFTR entry and a coupled two-CPU low-power path for platforms that require synchronized sequencing.

## Important APIs/Data Structures
- `exynos_cpuidle_pdata` points to platform-supplied callbacks for the coupled path.
- `exynos_enter_aftr` is the simple platform callback for non-coupled AFTR entry.
- `exynos_idle_driver` exposes WFI plus a non-coupled low-power state.
- `exynos_coupled_idle_driver` exposes WFI plus a `CPUIDLE_FLAG_COUPLED` low-power state and uses `cpuidle_coupled_parallel_barrier()`.

## Control Flow
- Probe chooses between the coupled and non-coupled driver based on SMP configuration and machine compatibility.
- In the non-coupled path, `exynos_enter_lowpower()` falls back to the safe WFI state if any other CPUs are online or if the caller is not CPU0.
- In the coupled path, both CPUs execute pre-hooks, synchronize at two barriers around the powerdown sequence, run CPU0/CPU1-specific callbacks, and then execute post-hooks.

## Dependencies
- Generic cpuidle framework and coupled-idle helper.
- Platform data callbacks from `linux/platform_data/cpuidle-exynos.h`.
- ARM cpuidle helpers and suspend support.

## Integration Points
- Built when `CONFIG_ARM_EXYNOS_CPUIDLE` is enabled.
- Delegates actual low-power sequencing to platform-provided callbacks, while the driver supplies cpuidle protocol integration.
- Couples explicitly to the generic `coupled.c` infrastructure on targeted SMP systems.

## Risks
- Heavy reliance on `platform_data` means the file itself does not validate the hardware-specific sequencing callbacks.
- The machine-compatibility switch hard-codes which systems require coupled operation.
- Incorrect barrier sequencing or callback behavior can affect both CPUs simultaneously.

## Test/Build Signals
- Build signal is inclusion of `cpuidle-exynos.o`.
- Runtime validation should cover both the single-CPU AFTR path and the synchronized coupled path on supported machines.
