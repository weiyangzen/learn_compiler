# Research: sources/linux/drivers/gpu/drm/panfrost/panfrost_device.c

## Purpose
This file implements Panfrost device lifecycle, hardware resource setup/teardown, exception naming, reset sequencing, and runtime/system power management. It is the central initialization path that brings up PM domains, reset, clocks, devfreq, regulators, MMIO, GPU, MMU, job manager, performance counters, and GEM support.

## Important APIs/Data Structures
It operates on `struct panfrost_device` and `struct panfrost_compatible`. Important helpers include `panfrost_pm_domain_init/fini()`, `panfrost_reset_init/fini()`, `panfrost_clk_init/fini()`, `panfrost_regulator_init/fini()`, `panfrost_device_init()`, `panfrost_device_fini()`, `panfrost_device_reset()`, `panfrost_exception_name()`, and `panfrost_exception_needs_reset()`. It exports `panfrost_pm_ops`.

## Control Flow
`panfrost_device_init()` initializes locks/lists, attaches PM domains, deasserts reset, enables clocks, initializes devfreq, enables regulators if OPP did not take over, maps MMIO, initializes GPU, MMU, job manager, performance counters, and GEM. Error labels unwind in reverse order. `panfrost_device_fini()` performs reverse teardown. Runtime resume optionally deasserts reset and enables clocks, resets device hardware, and resumes devfreq. Runtime suspend requires the job manager to be idle, suspends devfreq, masks GPU/MMU/JM IRQs, powers off GPU blocks, and optionally disables clocks/asserts reset. System suspend/resume wraps runtime PM and handles clock/regulator-off PM features.

## Dependencies
This file depends on reset, clock, regulator, platform device, PM domain, runtime PM, and all Panfrost subsystem headers. It assumes platform match data has provided valid compatible resource descriptions before initialization.

## Integration Points
`panfrost_drv.c` calls `panfrost_device_init()` from platform probe and `panfrost_device_fini()` from remove. GPU, MMU, and job code call `panfrost_device_reset()` or `panfrost_device_schedule_reset()` on faults. Exception naming is used by GPU, MMU, and job fault logging.

## Risks
Resource ordering is delicate: devfreq may claim regulator control, and fallback regulators must only be enabled when no OPP table was added. Runtime suspend must only proceed when job scheduling is idle; otherwise power-down can race active hardware. PM-domain count validation must match SoC data. Reset reinitializes GPU, MMU, and job interrupts, so callers must coordinate with scheduler state.

## Test/Build Signals
Build signals include successful linkage with every Panfrost subsystem. Runtime signals include clean probe/remove, correct unwind on injected failures, runtime PM autosuspend/resume without IRQ storms, successful system suspend/resume for PM feature variants, and accurate exception strings in fault logs.
