# Research: sources/linux/drivers/cpufreq/s3c64xx-cpufreq.c

## Purpose
- Implements cpufreq for Samsung S3C64xx by switching the ARM clock and, when available, coordinating `vddarm` regulator levels.
- Filters the static frequency table against both regulator capabilities and actual clock rounding support.

## Important APIs/Data Structures
- `struct s3c64xx_dvfs` and `s3c64xx_dvfs_table[]`: map voltage ranges to table entries.
- `s3c64xx_freq_table[]`: static cpufreq table.
- `s3c64xx_cpufreq_set_target()` and `s3c64xx_cpufreq_config_regulator()`.

## Control Flow
- `s3c64xx_cpufreq_init()` registers the cpufreq driver.
- `s3c64xx_cpufreq_driver_init()` accepts only CPU0, gets `armclk`, optionally gets `vddarm`, invalidates frequencies unsupported by the regulator or clock, and calls `cpufreq_generic_init()`.
- At runtime, upward transitions raise voltage before `clk_set_rate()`, while downward transitions lower voltage after the clock is reduced and attempt to restore the old clock if the post-drop voltage change fails.

## Dependencies
- Common clock framework and optional regulator support.
- Samsung-specific clock naming (`"armclk"`).

## Integration Points
- Registers as `"s3c"`.
- Uses `cpufreq_generic_get` and the generic frequency-table verification path.

## Risks
- Frequency validity is partly derived at runtime by mutating the static table entries to `CPUFREQ_ENTRY_INVALID`.
- If no regulator exists, the driver assumes the boot frequency is the maximum safe rate and invalidates higher entries.
- Only CPU0 is supported.

## Test/Build Signals
- `CPUFREQ_NEED_INITIAL_FREQ_CHECK` is set.
- Debug logging reports unsupported clock or regulator combinations during initialization.
