# Research: sources/linux/drivers/hwmon/gl518sm.c

## Purpose

This legacy I2C hwmon driver supports the Genesys Logic GL518SM monitor chip. It exposes voltage inputs, fan counts and limits, temperature, alarms, beep configuration, and fan divider controls through manually defined sysfs attributes.

## Important APIs/Data Structures

- `struct gl518_data` caches register values, chip revision type, alarm/beep masks, fan divider state, and a `mutex`-protected validity window.
- `enum chips` distinguishes revision `gl518sm_r00` from `gl518sm_r80`; only revision `r80` exposes `in0` through `in2` input readings.
- Conversion macros translate raw register encodings for temperature, fan RPM, voltages, VDD, boolean bits, and beep masks.
- `gl518_read_value()` and `gl518_write_value()` handle the chip's mixed byte/word register layout and its high-byte-first word convention.

## Control Flow

- I2C auto-detection checks SMBus byte/word support, chip ID `0x80`, reset bit state, and revision `0x00` or `0x80`.
- `gl518_probe()` allocates `gl518_data`, reads the revision, initializes the chip, selects the base attribute group and optional revision-specific group, then registers a devm hwmon device with groups.
- `gl518_update_device()` refreshes cached alarms, beep mask, voltage limits, fan counts, fan limits, temperature limits, fan dividers, fan auto mode, and voltage inputs every 1.5 seconds.
- Sysfs show/store callbacks convert between user units and register units, update the cached copy under `update_lock`, and write affected registers back to the chip.

## Dependencies

- I2C SMBus byte data and word data operations.
- hwmon sysfs helper macros such as `SENSOR_DEVICE_ATTR_*`.
- jiffies and mutex protection for cache coherency.
- Standard sysfs parsing and clamping helpers.

## Integration Points

- Scans normal I2C addresses `0x2c` and `0x2d` as an `I2C_CLASS_HWMON` driver named `gl518sm`.
- Registers manual attribute groups rather than using `hwmon_device_register_with_info()`.
- User-visible controls include fan minimums, fan dividers, voltage min/max limits, temperature max/hysteresis, alarm bits, beep bits, and beep enable.
- Revision `r80` adds voltage input attributes for channels unavailable on revision `r00`.

## Risks

- Several conversion macros evaluate arguments more than once; callers must avoid expressions with side effects.
- Fan divider writes preserve RPM intent by recalculating fan minimums, so invalid sequencing can affect alarm thresholds.
- Revision `r00` lacks some voltage inputs; exposing those attributes on the wrong revision would report unsupported readings.
- The chip uses nonstandard word byte order, making ordinary SMBus word helpers unsafe here.

## Test/Build Signals

- Build should validate all manual sysfs symbols and I2C driver registration.
- Detection can be tested with the expected chip ID, revision, and clear reset bit at addresses `0x2c` or `0x2d`.
- Runtime signals include stable cache refreshes at roughly 1.5-second intervals and correct readback after writing limits, fan dividers, and beep masks.
- Revision-specific testing should verify that `in0_input`, `in1_input`, and `in2_input` appear only for revision `0x80`.
