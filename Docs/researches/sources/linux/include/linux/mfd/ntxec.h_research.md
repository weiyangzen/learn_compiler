# Research: sources/linux/include/linux/mfd/ntxec.h

## Purpose

This header defines the common MFD state and small register-format helper for the Netronix embedded controller. It also records known firmware-version constants used to identify feature sets on Kobo and Tolino e-reader devices.

## Important APIs/Data Structures

`struct ntxec` contains the parent `struct device *dev` and shared `struct regmap *regmap` used by child drivers. `ntxec_reg8(u8 value)` converts an 8-bit register value into the 16-bit big-endian-aligned representation expected by EC registers whose significant byte is transmitted first over I2C. Firmware version macros include `NTXEC_VERSION_KOBO_AURA`, `NTXEC_VERSION_TOLINO_SHINE2`, and `NTXEC_VERSION_TOLINO_VISION`.

## Control Flow

There is no complex control flow. Consumers use `ntxec_reg8()` when preparing values for 8-bit-significant EC registers, while direct 16-bit values are used for registers that are truly big-endian 16-bit fields. Probe or feature-detection paths can compare firmware version reads against the known version macros to decide whether RTC, ADC, PWM, or home-pad child functions are available.

## Dependencies

The header includes `<linux/types.h>` and forward-declares `struct device` and `struct regmap`. Functional users depend on regmap-backed I2C access in the MFD core.

## Integration Points

This is the shared object passed from the Netronix EC MFD parent to child devices. The regmap pointer is the integration path for battery, RTC, ADC, PWM, input, or other EC functions. Firmware-version constants are integration points for board-specific compatibility and feature gating.

## Risks

The EC has mixed register formats: some registers are true big-endian 16-bit values, while others carry only an 8-bit value in the first transmitted byte. Using `ntxec_reg8()` on the wrong register, or omitting it on the right one, will shift values incorrectly. Version constants identify observed firmware builds, not a full capability schema, so feature detection should not overgeneralize from version equality alone.

## Test/Build Signals

Build signals include successful compilation of Netronix EC MFD and child drivers with the forward-declared types resolved. Runtime signals include correct regmap reads/writes over I2C, expected firmware version detection on supported devices, and correct behavior of 8-bit-significant register writes verified against hardware-visible EC state.
