# Research: sources/linux/drivers/hwmon/ltc2947-core.c

## Purpose
This file is the transport-independent core for the Analog Devices LTC2947 power and energy monitor. It exposes voltage, current, power, temperature, and 64-bit energy channels through the hwmon subsystem, while I2C and SPI wrappers provide only the regmap transport.

## Important APIs/Data Structures
`struct ltc2947_data` stores the regmap, device pointer, calculated energy LSB, and GPIO-output state. `ltc2947_core_probe()` is the exported entry point. The driver implements `struct hwmon_ops` with `.read`, `.write`, `.read_string`, and `.is_visible`, backed by `ltc2947_chip_info`. Register helpers read and write 16-, 24-, and 48-bit signed big-endian values after selecting page 0 or page 1.

## Control Flow
Probe allocates state, saves it as driver data, runs `ltc2947_setup()`, and registers the hwmon device. Setup clears status, initializes safe power thresholds, optionally configures an external clock and energy scale, applies firmware properties for accumulator polarity, deadband, and GPIO use, then enables continuous mode. Runtime reads dispatch by hwmon type to per-sensor conversion functions. Writes set thresholds or reset min/max history. Suspend sets shutdown; resume performs a wake read, waits, verifies control state, and re-enables continuous mode.

## Dependencies
The core depends on Linux regmap, hwmon, clk, device properties, bitfield helpers, and fixed-point math helpers. It also depends on symbols declared in `ltc2947.h` and exported to the I2C/SPI bus drivers.

## Integration Points
`ltc2947_of_match` and `ltc2947_pm_ops` are exported for bus drivers. Firmware properties include `adi,accumulator-ctl-pol`, `adi,accumulation-deadband-microamp`, `adi,gpio-out-pol`, and `adi,gpio-in-accum`. Hwmon labels distinguish `VP-VM`, `DVCC`, `IP-IM`, `Power`, `Ambient`, and `TEMPFAN`.

## Risks
Page selection is global to the device, so every multi-byte access must select the correct page before touching data registers. Scaling is integer-only and some defaults are chosen to avoid 32-bit overflow. GPIO input and output accumulator modes are mutually exclusive. Alarm reads must use one bulk transaction across status and alert registers; splitting that flow can violate datasheet behavior.

## Test/Build Signals
Build coverage requires the core plus at least one bus wrapper. Useful runtime checks are hwmon attribute presence, threshold read/write round trips, history reset writes, energy values with and without an external clock, suspend/resume wake behavior, and firmware-property validation failures.
