# Research: sources/linux/drivers/iio/adc/88pm886-gpadc.c

## Purpose

This file implements the Marvell 88PM886 PMIC GPADC IIO driver. It exposes internal voltage, external GPADC resistance, ground/microphone detection voltage, and internal temperature channels using a secondary I2C page regmap and runtime power management.

## Important APIs/Data Structures

- `struct pm886_gpadc` stores the GPADC-page regmap.
- `enum pm886_gpadc_channel` enumerates voltage, general-purpose ADC, detection, and temperature channels.
- `pm886_gpadc_regs` maps logical channel indexes to PM886 GPADC result registers.
- Channel macros define IIO voltage, resistance, and temperature channel specs with channel-specific LSB values stored in `chan->address`.
- `gpadc_get_raw()` bulk-reads 16-bit big-endian register data and returns the 12-bit result.
- `gpadc_get_resistance_ohm()` enables channel bias, searches for a usable bias current, computes resistance from raw microvolts and microamps, then disables bias.

## Control Flow

- Probe retrieves the parent PM886 chip, creates a dummy I2C device for the GPADC register page, initializes a regmap, sets IIO metadata, enables runtime PM with autosuspend, and registers the IIO device.
- `pm886_gpadc_read_raw()` resumes the device, delegates to `__pm886_gpadc_read_raw()`, then marks the device for autosuspend.
- Raw voltage/temperature reads call `gpadc_get_raw()`; scale and offset use the channel LSB and absolute-zero constants.
- Resistance reads enable bias on GPADC0..3, iterate configured bias current levels until voltage is in an acceptable range, and return the rounded resistance.
- Runtime resume enables the ADC block and all channels; runtime suspend clears the ADC enable bit.

## Dependencies

- PM886 MFD definitions, parent `struct pm886_chip`, I2C dummy-device support, regmap, runtime PM, and unit constants.
- IIO core channel and read_raw APIs.
- PM886-specific GPADC register and bias macros from `linux/mfd/88pm886.h`.

## Integration Points

- Platform ID `88pm886-gpadc` binds as an MFD child of the PM886 PMIC.
- The IIO device node inherits the parent firmware node with `device_set_node()`, allowing consumers to reference PMIC ADC channels.
- Kconfig/Makefile entries in the same ADC directory build this file through `CONFIG_88PM886_GPADC`.
- Runtime PM gates the GPADC hardware around every userspace or consumer read.

## Risks

- Resistance measurement changes bias-current registers and depends on empirical voltage thresholds; board-specific loads can fail bias selection.
- `gpadc_set_bias()` is called on cleanup even after earlier errors, and its return value is ignored to prioritize the original read result.
- Raw result parsing assumes big-endian 16-bit values with the lower four bits unused.
- The driver enables all channels on resume, which is simple but may consume more power than per-channel activation.

## Test/Build Signals

- Build signal: `CONFIG_88PM886_GPADC` depends on `MFD_88PM886_PMIC` and builds `88pm886-gpadc.o`.
- Probe signal: dummy GPADC I2C page creation, regmap initialization, runtime PM enable, and IIO registration succeed.
- Runtime signal: voltage/temp raw and scale reads work after runtime resume; resistance channels find a valid bias current without warning.
- Power signal: autosuspend should call hardware disable after reads and re-enable before the next read.
