# Research: sources/linux/drivers/iio/magnetometer/yamaha-yas530.c

## Purpose
Implements an I2C IIO driver for Yamaha YAS530/YAS532/YAS533/YAS537 3-axis magnetometers, including calibration extraction, runtime power management, and triggered buffering.

## Important APIs/Data Structures
`struct yas5xx_chip_info` is the variant dispatch table: device ID, product/version names, volatile registers, scale, temperature reference, and function pointers for measurement, calibration, offset measurement, and power-on. `struct yas5xx` stores calibration, hard offsets, mount matrix, regmap, regulators, reset GPIO, mutex, and scan buffer. `struct yas5xx_calibration` holds linearization and temperature-compensation coefficients.

## Control Flow
Probe enables `vdd`/`iovdd`, handles reset, creates regmap, validates device ID, reads OTP calibration, powers on the variant, optionally searches hard offsets with the init coil, configures channels/buffer, registers IIO, and enables autosuspend. Direct reads and triggered buffers resume the chip, call the variant `get_measure()` function, and autosuspend. YAS530/YAS532/YAS533 measure raw `t/x/y1/y2`, linearize, temperature-compensate, and transform to XYZ. YAS537 has separate measurement and calibration paths.

## Dependencies
Depends on I2C regmap, regulators, optional GPIO reset, PM runtime, IIO triggered buffers, mount-matrix support, unaligned access helpers, and random pool contribution for calibration bytes.

## Integration Points
Matches `"yamaha,yas530"`, `"yamaha,yas532"`, `"yamaha,yas533"`, and `"yamaha,yas537"`. Exposes processed temperature, magnetic raw/scale, mount matrix, full scan mask, and triggered buffer samples.

## Risks
Calibration bit extraction is dense and variant-specific. The YAS537 formulas are partially unknown, with comments noting missing compensation. Power sequencing, reset polarity, and regulator delays are critical. Runtime resume re-runs only power-on, not full offset search.

## Test/Build Signals
Build requires PM runtime, regulator, GPIO, IIO buffer, and regmap support. Runtime signals include detected product/version, calibration debug logs, successful offset discovery where applicable, direct XYZ reads, mount-matrix output, buffer samples, and autosuspend resume correctness.
