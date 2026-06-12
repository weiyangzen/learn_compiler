# Research: sources/linux/drivers/input/joystick/qwiic-joystick.c

## Purpose
This I2C input driver supports the SparkFun Qwiic Joystick. It polls firmware data registers and reports two 10-bit axes plus a thumb button.

## Important APIs/data structures
`struct qwiic_jsk` stores the input device, I2C client, and physical path. `struct qwiic_ver` represents firmware version data, and `struct qwiic_data` holds big-endian X/Y values plus thumb state. Constants define register offsets, axis maximum, fuzz/flat, and poll interval bounds.

## Control flow
`qwiic_probe()` reads the firmware version block, allocates managed state/input, configures BUS_I2C identity, sets ABS_X/ABS_Y and BTN_THUMBL capabilities, installs input polling, sets poll intervals, and registers the input device. `qwiic_poll()` reads the data block, converts big-endian axes to 10-bit values, reports the active-low thumb button, and syncs.

## Dependencies
The file depends on I2C SMBus block reads, input polling, optional OF matching, endian helpers, and the input core.

## Integration points
It registers an `i2c_driver` named `qwiic-joystick` with OF compatible `sparkfun,qwiic-joystick` and an I2C modalias based on `KBUILD_MODNAME`. The input device physical path is `i2c/<device>`.

## Risks
Polling silently returns on short reads, so transient I2C failures may be invisible except through missing events. Axis values are shifted by 6 from a 16-bit register, assuming the firmware always left-aligns 10-bit samples. No open/close power management is implemented.

## Test/build signals
Build with I2C/input support. Runtime checks should verify firmware version read at probe, polling at 16 ms default, correct 0..1023 axis range, active-low thumb behavior, and OF/modalias binding.
