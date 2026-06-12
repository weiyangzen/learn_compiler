# Research: sources/linux/drivers/hwmon/lochnagar-hwmon.c

## Purpose

`lochnagar-hwmon.c` is a platform hwmon driver for Cirrus Logic Lochnagar2 board monitoring features. It exposes current, voltage, temperature, and average power measurements for named Lochnagar supply channels using the parent MFD regmap and the board's IMON measurement engine.

## Important APIs and Data Structures

- `lochnagar_chan_names[]` names eight monitored supplies: `DBVDD1`, `1V8 DSP`, `1V8 CDC`, `VDDCORE DSP`, `AVDD 1V8`, `SYSVDD`, `VDDCORE CDC`, and `MICVDD`.
- `struct lochnagar_hwmon` stores the parent regmap and per-channel `power_nsamples` used for average power measurement windows.
- `enum lochnagar_measure_mode` selects current, voltage, or temperature measurements.
- `float_to_long()` converts the hardware's IEEE-754 single-precision readings into scaled integer hwmon units.
- `do_measurement()`, `request_data()`, `read_sensor()`, and `read_power()` orchestrate measurement, polling, result retrieval, and unit conversion.
- `lochnagar_ops` provides `.is_visible`, `.read`, `.read_string`, and `.write` callbacks.

## Control Flow

Probe allocates state, obtains the parent MFD regmap through `dev_get_regmap(dev->parent, NULL)`, initializes every power averaging window to 96 samples, and registers a hwmon device named `Lochnagar`. Reads trigger synchronous hardware measurements. `do_measurement()` enables IMON for a channel/mode, configures sample count, polls for configuration completion, starts measurement, sleeps based on sample count, polls for done, and clears the control register. `request_data()` asks the hardware for the selected channel result and combines two 16-bit data registers into a 32-bit float representation.

Voltage, current, and temperature reads use one sample and scale to milli-units. Power reads use a fixed 5 V voltage for `SYSVDD`; other channels first measure voltage, then measure current over the configured sample window and multiply the absolute values. Writes are limited to `power*_average_interval`, which is clamped and converted back to a sample count.

## Dependencies

- Lochnagar MFD headers and register definitions: `<linux/mfd/lochnagar.h>` and `<linux/mfd/lochnagar2_regs.h>`.
- Linux regmap and `regmap_read_poll_timeout()`.
- Linux hwmon modern callback API.
- Platform driver and OF matching for `cirrus,lochnagar2-hwmon`.
- Sleep/delay helpers and 64-bit math helpers.

## Integration Points

- Registers a `platform_driver` named `lochnagar-hwmon`.
- Exposes one temperature input channel, eight current channels with labels, eight voltage channels with labels except `SYSVDD` voltage is hidden, and eight power average channels with labels and writable average intervals.
- Relies on the parent Lochnagar MFD device to provide the regmap; it has no independent bus discovery.

## Risks

- The local source contains a duplicated `*val = power;` assignment in `read_power()`; it is harmless but indicates source inconsistency.
- Measurements are synchronous and can sleep/poll for up to hundreds of milliseconds for high sample counts, so frequent sysfs reads may be slow.
- There is no explicit serialization around the shared IMON control registers; concurrent hwmon reads could interleave unless external hwmon/core access serialization is sufficient.
- `float_to_long()` assumes hardware never returns NaN and clamps only positive overflow to `LONG_MAX`; unusual hardware values should be considered in tests.
- `SYSVDD` uses a hard-coded 5 V value for power and hides voltage input, making board assumptions part of driver behavior.

## Test and Build Signals

- Build requires the Lochnagar MFD headers and register macros to be available in the same kernel tree.
- Runtime tests should read each sensor type, verify labels and `SYSVDD` voltage invisibility, change average intervals, and stress repeated reads for polling timeout behavior.
- A useful hardware-in-loop test should compare computed power against separate voltage/current reads for non-`SYSVDD` channels.
