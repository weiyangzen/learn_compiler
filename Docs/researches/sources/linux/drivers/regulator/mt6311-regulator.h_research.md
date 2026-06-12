# Research: sources/linux/drivers/regulator/mt6311-regulator.h

## Purpose
This local header defines MT6311 register addresses and bit masks used by the MT6311 regulator driver.

## Important APIs/Data Structures
The header provides register constants for chip ID, top interrupt control/monitoring, DVFS buck control registers, LDO control registers, over-current feedback, and frequency-meter registers. It also defines masks for interrupt polarity/enable/status, DVFS enable and voltage-control selection, buck enable and selector fields, and VBIASN LDO enable.

## Control Flow
The header has no executable flow. `mt6311-regulator.c` consumes these definitions when initializing regmap bounds, reading the chip ID, and constructing regulator descriptors for buck and LDO control.

## Dependencies
The header depends on the including C file to provide ordinary C preprocessing context and any bit macro definitions needed by surrounding code. It is specific to the MT6311 regulator driver and not a public API in this subset.

## Integration Points
The main integration point is `mt6311-regulator.c`, where register constants become descriptor fields such as enable register, voltage selector register, and masks. The chip ID register is also used to gate probe on supported MT6311 revisions.

## Risks
Incorrect masks in this header would directly corrupt regulator enable or voltage selection. The header contains many register constants that are not currently used by the driver, which can invite stale definitions if the hardware documentation changes. The maximum register used in regmap configuration must remain aligned with the highest accessed register.

## Test/Build Signals
The primary build signal is successful compilation of `mt6311-regulator.c`. Hardware or register-map validation should confirm `MT6311_SWCID`, buck control addresses, selector masks, and LDO enable masks against supported MT6311 revisions.
