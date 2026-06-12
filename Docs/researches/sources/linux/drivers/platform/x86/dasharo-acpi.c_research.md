# Research: sources/linux/drivers/platform/x86/dasharo-acpi.c

## Purpose
`dasharo-acpi.c` exposes Dasharo firmware-provided thermal and fan telemetry through the Linux hwmon subsystem. It discovers ACPI-reported capabilities for temperature, fan PWM duty, and fan tachometer channels, then maps those channels to standard hwmon attributes.

## Important APIs/Data Structures
`enum dasharo_feature` partitions the firmware interface into temperature, fan PWM, and fan tach features. `struct dasharo_capability` records a feature group, index, and generated channel label; `struct dasharo_data` owns all capability arrays and per-feature counts. ACPI methods are `GFCP` for capability counts, `GTMP` for temperature, `GFTH` for fan tach, and `GFDC` for fan duty. The driver registers `struct hwmon_chip_info` with `devm_hwmon_device_register_with_info`.

## Control Flow
`dasharo_probe()` allocates driver data, iterates all feature types, and calls `dasharo_fill_feature_caps()` for each. Capability discovery loops through up to eight groups per feature; for each positive `GFCP` count, it records channel `(group,index)` pairs until the per-feature cap limit is reached. hwmon read callbacks validate the channel, evaluate the appropriate ACPI method, and convert temperature from degrees Celsius to millidegrees. Visibility callbacks hide unused channels from the fixed 24-channel hwmon templates.

## Dependencies
The driver depends on ACPI platform-device matching, hwmon, `linux/units.h` for temperature scaling, and managed device allocation/registration. It is bound by ACPI ID `DSHR0001`.

## Integration Points
The module integrates with ACPI firmware through named control methods and with userspace through standard hwmon files such as `temp*_input`, `temp*_label`, `fan*_input`, `fan*_label`, and `pwm*_input`. It does not expose custom sysfs outside hwmon.

## Risks
`dasharo_group_names` is sparse; if firmware reports a group without a label entry, `scnprintf("%s %d", NULL, i)` may produce invalid behavior. Capability counts are truncated at 24, so firmware reporting more channels silently loses later channels. PWM channels are read-only even though hwmon PWM files are often writable, which may surprise userspace but matches the implemented ACPI method set.

## Test/Build Signals
Build requires ACPI and HWMON. Probe should be tested on a system exposing `DSHR0001`, with `GFCP` returning sane counts. Runtime checks should verify only discovered channels are visible and temperature scaling returns millidegrees. Error injection or firmware absence should produce `-ENODEV` without registering bogus channels.
