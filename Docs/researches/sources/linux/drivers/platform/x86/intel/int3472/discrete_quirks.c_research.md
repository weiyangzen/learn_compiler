# Research: sources/linux/drivers/platform/x86/intel/int3472/discrete_quirks.c

## Purpose
This file contains DMI-based quirks for INT3472 discrete GPIO handling.

## Important APIs/Data Structures
`lenovo_miix_510_quirks` sets `avdd_second_sensor` to `i2c-OVTI2680:00`. The exported `skl_int3472_discrete_quirks` DMI table matches Lenovo Miix 510-12IKB systems.

## Control Flow
There is no executable logic in this file. `discrete.c` calls `dmi_first_match()` on the table and copies matching quirk data into the per-device INT3472 state.

## Dependencies
The file depends on DMI matching and INT3472 platform-data quirk structures.

## Integration Points
The quirk lets `skl_int3472_register_regulator()` map an AVDD GPIO regulator to a second camera sensor consumer in addition to the primary sensor.

## Risks
DMI matches must be precise to avoid applying a second-sensor regulator mapping on unrelated systems. A hard-coded I2C device name can break if firmware naming changes.

## Test/Build Signals
Runtime signal is correct regulator consumer mapping on Lenovo Miix 510-12IKB. Build signal is successful linkage of `skl_int3472_discrete_quirks` into the discrete composite object.
