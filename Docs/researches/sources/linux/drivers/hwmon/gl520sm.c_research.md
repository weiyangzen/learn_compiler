# Research: sources/linux/drivers/hwmon/gl520sm.c

## Purpose

This I2C hwmon driver supports the Genesys Logic GL520SM monitor chip. It exposes voltages, temperature sensors, fan sensors, CPU VID, alarms, beep masks, fan dividers, and an extra channel that can operate as either a second temperature sensor or a fifth voltage input.

## Important APIs/Data Structures

- `struct gl520_data` holds cached register values, fan dividers, alarm masks, VRM value, `two_temps` channel mode, and the update mutex.
- Register arrays such as `GL520_REG_IN_INPUT`, `GL520_REG_TEMP_INPUT`, and related limit arrays abstract per-channel register addresses.
- `extra_sensor_type` module parameter forces the dual-purpose extra channel to temperature or voltage, otherwise the chip configuration determines it.
- `vid_which_vrm()` from `hwmon-vid.c` selects the VID conversion table used by `cpu0_vid`.

## Control Flow

- `gl520_detect()` requires SMBus byte/word functionality and checks chip ID `0x20`, revision bits, and configuration reset state.
- `gl520_probe()` allocates state, stores it as I2C client data, initializes the chip, and registers base plus mode-specific sysfs groups.
- `gl520_init_client()` sets alarm mask and VRM, applies the optional extra-channel mode override, enables monitoring, refreshes the cache, masks absent fan alarms, and writes the beep mask.
- `gl520_update_device()` caches alarms, beep state, voltage inputs/limits, fan counts/limits/dividers, temperature inputs/limits, and dual-purpose channel data.

## Dependencies

- I2C SMBus byte and word transactions with helper functions that account for the GL520 word register convention.
- hwmon sysfs helper macros and manual `attribute_group` construction.
- `hwmon-vid` for CPU VID conversion.
- jiffies and mutexes for cached updates.

## Integration Points

- Scans I2C addresses `0x2c` and `0x2d` as `gl520sm`.
- Exposes either `temp2_*` or `in4_*` attributes depending on `two_temps`.
- Provides alarm and beep bit attributes for all supported input, fan, and temperature channels.
- Uses legacy group-based hwmon registration rather than generated `hwmon_chip_info`.

## Risks

- The extra sensor mode changes the attribute surface; userspace must not assume both `temp2` and `in4` exist.
- Fan divider changes rewrite fan minimum thresholds, which can perturb configured alarm points if conversion is wrong.
- The driver masks fan alarm bits when fan minimum is zero; this suppresses alarms by design for disabled fan channels.
- VID reporting depends on CPU model heuristics from another module and may be unavailable or zero on unsupported CPUs.

## Test/Build Signals

- Build should resolve `vid_which_vrm()` and all manual sysfs callbacks.
- Probe success requires chip ID/revision/config checks and valid SMBus operations.
- Runtime tests should cover the `extra_sensor_type` parameter values `0`, `1`, and `2`.
- Read/write tests should verify voltage and temperature limit round trips, fan divider updates, beep mask persistence, and alarm masking.
