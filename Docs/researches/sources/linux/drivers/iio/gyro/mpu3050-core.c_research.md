# Research: sources/linux/drivers/iio/gyro/mpu3050-core.c

## Purpose
This file implements the common IIO core for the InvenSense MPU3050 gyroscope, including register programming, calibration, sampling, FIFO/triggered buffering, interrupt handling, regulators, mount matrix, and runtime PM.

## Important APIs/Data Structures
- `struct mpu3050` is declared in `mpu3050.h` and stores device, regmap, regulators, configuration, trigger, FIFO state, timestamps, and optional I2C mux.
- `mpu3050_read_raw()` and `mpu3050_write_raw()` expose raw gyro/temp data, scale, calibration bias, sample frequency, and LPF settings.
- `mpu3050_trigger_handler()` and buffer setup callbacks handle FIFO/scanned capture.
- `mpu3050_common_probe()` and `mpu3050_common_remove()` are called by the I2C wrapper.

## Control Flow
Common probe allocates and initializes state, enables regulators, reads mount matrix and interrupt properties, initializes hardware, sets channels/attributes, configures buffers and optional triggers, registers the IIO device, and enables runtime PM. Sampling startup configures clock source, full-scale, low-pass filter, sample divider, interrupts, and FIFO as needed. IRQ handlers timestamp data-ready events and drive nested trigger polling.

## Dependencies
The core depends on regmap, regulator bulk APIs, IIO core, IIO buffers/triggers, runtime PM, firmware property parsing, and the header-defined common state. It is built into a composite `mpu3050` module with the I2C wrapper.

## Integration Points
`mpu3050-i2c.c` supplies the regmap, IRQ, name, and I2C mux plumbing. User space sees temp and X/Y/Z gyro channels, calibration controls, sampling/filter controls, mount matrix, and buffered scan data.

## Risks
The device can act as an I2C pass-through hub, so power state affects downstream mux access. FIFO footer handling and hardware timestamping are stateful. Interrupt polarity/latch/open-drain properties must match board wiring. Calibration and filter writes must preserve register bitfields.

## Test/Build Signals
Build with `CONFIG_MPU3050_I2C` and selected `MPU3050` core. Runtime signals include chip-ID validation, regulator enablement, hardware init, readable raw axes/temp, accepted calibration/sample/filter writes, working IRQ trigger/FIFO buffers, I2C mux pass-through, and runtime suspend/resume.
