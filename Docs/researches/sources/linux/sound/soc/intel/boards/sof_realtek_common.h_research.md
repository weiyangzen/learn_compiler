# Research: sources/linux/sound/soc/intel/boards/sof_realtek_common.h

## Purpose
This header exposes Realtek amplifier DAI names, ACPI-derived device names, and helper prototypes for Intel SOF machine drivers.

## Important APIs and Data Structures
It defines constants and prototypes for RT1011, RT1015P, RT1015, RT1308, and RT1019P helpers, including codec-conf setup APIs where needed.

## Control Flow
There is no runtime control flow. Board drivers use these declarations when completing generated amplifier DAI links.

## Dependencies
The header depends on ASoC and Intel SSP ACPI codec identifiers.

## Integration Points
It is included by SOF RT5682, NAU8825, SSP amp, and other machine drivers that can pair a headset codec with Realtek speaker amps.

## Risks
The device-name macros assume standard ACPI/I2C instance naming. Helper functions should be preferred over direct use when codec counts or prefixes vary.

## Test and Build Signals
Build should resolve Realtek ACPI HID macros and the helper prototypes. Runtime behavior is validated by the implementation and consuming drivers.
