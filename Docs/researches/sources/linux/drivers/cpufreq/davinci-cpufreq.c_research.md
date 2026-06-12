# Research: sources/linux/drivers/cpufreq/davinci-cpufreq.c

## Purpose
This file implements a CPUFreq driver for TI DaVinci platforms, wrapping platform-data frequency tables and voltage callbacks around clock-rate changes on the ARM clock.

## Important APIs/Data Structures
- `struct davinci_cpufreq` stores the device pointer, the ARM clock, an optional async clock, and the async clock's baseline rate.
- Platform-specific data comes from `struct davinci_cpufreq_config` supplied via `pdev->dev.platform_data`, notably `freq_table`, optional `init`, and optional `set_voltage`.
- `davinci_driver` is the registered `struct cpufreq_driver`, using `cpufreq_generic_frequency_table_verify`, `davinci_target`, `cpufreq_generic_get`, and `davinci_cpu_init`.

## Control Flow
- `davinci_cpufreq_init()` installs a platform driver whose probe is `davinci_cpufreq_probe()`.
- Probe validates platform data, acquires the ARM clock and optional async clock, records the async baseline rate, and registers the cpufreq driver.
- `davinci_cpu_init()` restricts operation to CPU0, calls the platform `init` hook if provided, assigns `policy->clk`, and invokes `cpufreq_generic_init()` with the supplied frequency table and a fixed 2 ms transition latency budget.
- Frequency changes go through `davinci_target()`: if scaling up and `set_voltage` exists, raise voltage first; call `clk_set_rate()` on the ARM clock; reapply the async clock rate if present; and if scaling down, lower voltage afterward.
- Removal unregisters the cpufreq driver and releases clocks.

## Dependencies
- Depends on the cpufreq core, the common frequency-table helpers, the clock framework, platform-device infrastructure, and DaVinci-specific platform data from `<linux/platform_data/davinci-cpufreq.h>`.
- Voltage scaling is delegated entirely to board/platform callback code.

## Integration Points
- Registers as a cpufreq driver named `"davinci"` and uses the generic cpufreq core flow for policy creation and table verification.
- Board files or platform code must provide `davinci_cpufreq_config` and the associated frequency table; without them probe fails.
- Uses the ARM clock as `policy->clk`, so generic current-frequency reads work through the cpufreq core's `cpufreq_generic_get()`.

## Risks
- The driver depends on legacy `platform_data`; if that data is missing or partially populated, the driver fails or scales without voltage coordination.
- `davinci_target()` does not attempt rollback if the async clock rate restore fails after the ARM clock has changed.
- Only CPU0 is supported, reflecting a uniprocessor/shared-clock design. Extending it without rethinking the policy assumptions would be unsafe.

## Test/Build Signals
- Build signals include successful linkage against cpufreq, clk, and platform-data interfaces.
- Runtime signals are successful probe, creation of one cpufreq policy, and correct voltage-before-up/voltage-after-down behavior if the platform callback is provided.
- Good regressions include probing with and without the optional async clock, transition failures from `clk_set_rate()`, and validation that the provided frequency table matches reachable clock rates.
