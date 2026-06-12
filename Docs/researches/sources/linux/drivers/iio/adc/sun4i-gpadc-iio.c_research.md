# Research: sources/linux/drivers/iio/adc/sun4i-gpadc-iio.c

## Purpose
This file implements the older Allwinner sun4i/sun5i/sun6i GPADC IIO driver, including voltage ADC channels, optional temperature sensing, MFD-backed interrupt operation, standalone DT temperature-only operation for sun8i-a33 THS, runtime PM, and optional thermal-zone integration.

## Important APIs/Data Structures
- `struct gpadc_data` provides SoC-specific temperature offset/scale, touchscreen mode bits, ADC select bits, channel-select helper, and channel mask.
- `struct sun4i_gpadc_iio` stores the IIO device, completion, latest ADC/temp samples, regmap, IRQ numbers and ignore flags, SoC data, mode flags, thermal zone, and read mutex.
- Static channel tables represent ADC+temp, ADC-only, and temperature-only variants.
- `sun4i_gpadc_read()` is the shared IRQ-driven conversion helper for ADC FIFO data and temperature data.
- `sun4i_irq_init()` maps MFD IRQ names through the parent regmap IRQ controller and requests disabled IRQs guarded by atomic ignore flags.

## Control Flow
Probe allocates IIO state, sets direct mode, then chooses standalone DT setup if the platform device has an OF node or MFD setup otherwise. Standalone DT maps MMIO and creates a regmap for the sun8i-a33 temperature sensor. MFD setup uses the parent regmap, installs FIFO and optional temperature IRQs, registers an IIO hwmon map when thermal support is enabled, and selects either ADC+temp or ADC-only channels.

Runtime resume programs ADC clocking, touchscreen mode, filter, and periodic temperature sampling; runtime suspend disables ADC and temperature blocks. Raw reads acquire runtime PM, configure FIFO/temperature conversion mode, enable the chosen IRQ, wait up to one second for completion, copy the ISR-filled sample, then disables the IRQ and autosuspends.

Thermal integration calls the temperature read helper, applies SoC-specific offset and scale, and returns millidegree values through `thermal_zone_device_ops`.

## Dependencies
- Depends on MFD `sun4i-gpadc` definitions and regmap IRQs for the MFD path.
- Uses regmap, platform devices, runtime PM autosuspend, IIO maps, thermal OF registration, completions, and optional direct MMIO regmap initialization.

## Integration Points
- Platform IDs `sun4i-a10-gpadc-iio`, `sun5i-a13-gpadc-iio`, and `sun6i-a31-gpadc-iio` feed MFD SoC data.
- OF compatible `allwinner,sun8i-a33-ths` uses the standalone temperature-only path.
- When `CONFIG_THERMAL_OF` is enabled, the driver may expose a thermal sensor and an `iio_hwmon` mapping named `temp_adc`.

## Risks
- The read path calls `pm_runtime_get_sync()` but does not check its return value.
- IRQs are enabled per conversion because the IP can generate continuous interrupts; incorrect ignore-flag or disable sequencing can cause spurious completions.
- Mode switching requires fixed `mdelay(10)` and `mdelay(100)` delays; conversion performance and correctness depend on these settling assumptions.
- Thermal support changes the channel list and IRQ setup, so builds with and without `CONFIG_THERMAL_OF` have different user-visible behavior.

## Test/Build Signals
- Build tests should cover MFD/regmap IRQ and standalone MMIO paths, with and without `CONFIG_THERMAL_OF`.
- Runtime tests should cover ADC raw reads, temperature reads, thermal-zone reads, autosuspend behavior, IRQ timeout handling, and removal cleanup of IIO maps and PM.
