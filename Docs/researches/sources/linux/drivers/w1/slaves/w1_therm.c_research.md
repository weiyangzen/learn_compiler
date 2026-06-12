# Research: sources/linux/drivers/w1/slaves/w1_therm.c

## Purpose
`w1_therm.c` implements the 1-Wire thermal sensor families DS18S20, DS1822, DS18B20, DS1825, and DS28EA00. It exposes temperature readings, scratchpad-style `w1_slave` output, configuration attributes, optional hwmon integration, and a master-level bulk conversion trigger.

## Important APIs/data structures
- Family ids `0x10`, `0x22`, `0x28`, `0x3b`, and `0x42`.
- `struct w1_therm_family_converter`: per-family conversion, timing, resolution, write, and bulk-read capabilities.
- `struct w1_therm_family_data`: per-slave cached ROM bytes, refcount, power mode, resolution, conversion state, conversion-time override, feature bits, and converter pointer.
- `struct therm_info`: scratchpad data, CRC, and verdict.
- Core helpers: `convert_t()`, `read_scratchpad()`, `write_scratchpad()`, `copy_scratchpad()`, `recall_eeprom()`, `trigger_bulk_read()`.
- Sysfs attributes: `w1_slave`, `temperature`, `ext_power`, `resolution`, `eeprom_cmd`, `alarms`, `conv_time`, `features`, optional `w1_seq`, and master-level `therm_bulk_read`.

## Control flow
- Module init iterates over `w1_therm_families` and registers each family, marking registration failures as broken.
- Add-slave allocates family data, links the converter, conditionally creates the master `therm_bulk_read` file, reads power mode, reads resolution if supported, and initializes conversion state.
- A temperature read either consumes a completed bulk conversion or triggers `CONVERT_TEMP`, uses strong pullup or sleep/polling based on power mode and feature flags, reads scratchpad, validates CRC8, and converts raw data to millidegrees Celsius.
- Resolution and alarm stores read scratchpad state, rewrite only relevant scratchpad bytes, and optionally save to EEPROM through `eeprom_cmd`.
- DS28EA00 `w1_seq` uses chain-mode commands to determine physical sequence on the bus.
- Remove decrements bulk-read counters, removes the master-level file when needed, waits for per-slave refcount users, and frees family data.

## Dependencies
- Generic w1 reset, Match ROM, Skip ROM, byte/block I/O, strong pullup, and CRC8 APIs.
- Optional HWMON support through `hwmon_device_register_with_info()`.
- Kernel sleep/jiffies APIs for conversion timing and measurement.
- Device sysfs attributes and module family registration.

## Integration points
- Binds five family ids in one module and exposes module aliases for each.
- Uses `w1_family_ops.chip_info` so the w1 core can register hwmon devices when available.
- Adds `therm_bulk_read` to the master device only while at least one attached slave supports bulk conversion.
- Provides the longstanding `w1_slave` ABI while adding more structured attributes.

## Risks
- Thermal conversion timing is hardware- and clone-dependent; the driver includes overrides and measurement because defaults can be insufficient.
- Strong pullup and poll-completion are incompatible in parasite-power mode; feature flags are modified to avoid that.
- Refcount handling protects sleeping conversions during detach, but long sleeps delay removal.
- `resolution_show()` assumes a get-resolution function exists; DS18S20 omits the resolution attribute to avoid this path.
- Several sysfs stores return `size` after parse or device errors to avoid repeated sysfs callbacks, which can hide failures from userspace.

## Test/build signals
- Module aliases for `0x10`, `0x22`, `0x28`, `0x3b`, and `0x42`.
- Runtime attributes vary by family; DS18S20 lacks `resolution`, DS28EA00 adds `w1_seq`.
- Optional hwmon device named `w1_slave_temp` appears when HWMON is reachable.
- Reading `temperature` returns millidegrees Celsius; reading `w1_slave` returns scratchpad bytes, CRC verdict, cached bytes, and `t=<millidegrees>`.
