# Research: sources/linux/drivers/cpuidle/cpuidle-mvebu-v7.c

## Purpose
This driver supports Armada 370, Armada XP, and Armada 38x cpuidle states. It wraps SoC-specific CPU suspend callbacks in common cpuidle plumbing and exposes platform-tailored state tables.

## Important APIs/Data Structures
- `mvebu_v7_cpu_suspend` is a platform callback passed through `platform_data`.
- `MVEBU_V7_FLAG_DEEP_IDLE` marks deep-idle states that should request a deeper suspend mode.
- `armadaxp_idle_driver`, `armada370_idle_driver`, and `armada38x_idle_driver` are three static driver tables chosen by platform ID.
- `mvebu_v7_enter_idle()` wraps the suspend callback with CPU PM and cpuidle trace hooks.

## Control Flow
- Probe selects the correct static driver from `pdev->id_entry->driver_data`, stores the suspend callback, and registers the driver.
- State entry checks whether the chosen state carries the deep-idle flag and passes that boolean into the platform suspend callback.

## Dependencies
- Generic cpuidle framework.
- ARM CPU PM and suspend infrastructure.
- Platform device ID matching plus legacy `platform_data`.

## Integration Points
- Enabled by `CONFIG_ARM_MVEBU_V7_CPUIDLE`.
- Uses per-platform static state tables rather than DT-described states.
- Depends on external Marvell platform code to instantiate the platform device with the right callback.

## Risks
- Legacy `platform_data` coupling means the file alone does not validate the hardware-specific suspend function.
- The three supported SoC families expose different state definitions, so ID mismatches would register the wrong table.

## Test/Build Signals
- Build signal is inclusion of `cpuidle-mvebu-v7.o`.
- Runtime validation should confirm the correct platform ID match and successful entry into both shallow and deep idle states where available.
