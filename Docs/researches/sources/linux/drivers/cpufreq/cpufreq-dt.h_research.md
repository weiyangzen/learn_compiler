# Research: sources/linux/drivers/cpufreq/cpufreq-dt.h

## Purpose
`cpufreq-dt.h` is the small local interface shared by the generic `cpufreq-dt` driver and SoC-specific wrappers that need to pass extra policy hooks or instantiate a `cpufreq-dt` platform device.

## Important APIs/data structures
- `struct cpufreq_dt_platform_data`:
  - `have_governor_per_policy`
  - `get_intermediate`
  - `target_intermediate`
  - `suspend`
  - `resume`
- Exported helper declaration:
  - `struct platform_device *cpufreq_dt_pdev_register(struct device *dev);`

## Control flow
- No runtime control flow lives in the header itself.
- The structure defines how wrapper drivers can customize the generic driver:
  - enable governor-per-policy mode
  - supply intermediate-frequency transition hooks
  - override suspend/resume behavior.

## Dependencies
- Minimal dependency surface: `linux/types.h` and a forward declaration of `struct cpufreq_policy`.

## Integration points
- Used by `cpufreq-dt.c` to consume optional platform data.
- Used by wrapper drivers such as Airoha and Armada 37xx to steer `cpufreq-dt`.
- Used by `cpufreq-dt-platdev.c` allowlist entries that need per-machine platform-data defaults.

## Risks
- The interface is intentionally tiny, so wrapper drivers needing behavior outside these hooks must create separate cpufreq drivers instead of layering on `cpufreq-dt`.

## Test/build signals
- Header compilation from multiple translation units is the only direct build signal.
- The presence of suspend/resume and intermediate-frequency hooks shows the intended extension surface of `cpufreq-dt`.
