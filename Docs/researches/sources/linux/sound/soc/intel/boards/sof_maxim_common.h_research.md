# Research: sources/linux/sound/soc/intel/boards/sof_maxim_common.h

## Purpose
This header exposes shared Maxim amplifier constants and helper APIs used by Intel SOF machine drivers.

## Important APIs and Data Structures
It defines DAI names and ACPI-derived device names for MAX98373, MAX98390, MAX98357A, and MAX98360A. It declares DAI-link and codec-conf helper functions for those amplifier families.

## Control Flow
There is no runtime control flow. Board drivers select the appropriate helper based on detected `amp_type`.

## Dependencies
It depends on ASoC and Intel SSP ACPI codec identifiers. Consumers must link with `sof_maxim_common.c`.

## Integration Points
Used by SOF DA7219, RT5682, NAU8825, CS42L42, and other board drivers to avoid duplicating amp DAI-link setup.

## Risks
The static ACPI instance-name macros assume conventional I2C numbering. Boards with different enumeration require implementation-side detection or separate handling.

## Test and Build Signals
Build should resolve ACPI HID macros and exported helper prototypes. Runtime behavior is validated through the corresponding `.c` helper and consuming board drivers.
