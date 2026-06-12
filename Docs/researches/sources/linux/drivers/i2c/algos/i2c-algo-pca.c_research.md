# Research: sources/linux/drivers/i2c/algos/i2c-algo-pca.c

## Purpose
This file implements the generic I2C algorithm for PCA9564 and PCA9665 controller chips. It drives controller registers through adapter-supplied byte read/write callbacks and exposes a normal `i2c_algorithm`.

## Important APIs/Data Structures
The adapter provides `struct i2c_algo_pca_data` through `algo_data`, including register access callbacks, `wait_for_completion_cb`, reset support, selected clock, chip type, and cached bus timing settings. Exported functions are `i2c_pca_add_bus()` and `i2c_pca_add_numbered_bus()`.

## Control Flow
`pca_init()` probes chip type, computes clock/timing settings, resets the controller, and installs `pca_algo`. `pca_xfer()` waits for the bus idle state `0xf8`, then runs a state-machine over PCA status codes: START, address ACK/NAK, transmit ACK/NAK, receive ACK/NACK, arbitration loss, and bus errors. Successful multi-message transfers use repeated START between messages and STOP at the end.

## Dependencies
The file depends on `linux/i2c-algo-pca.h` for register constants and data types, I2C core APIs for adapter registration, and jiffies for idle timeout checks.

## Integration Points
Board or platform drivers owning PCA9564/PCA9665 hardware supply register callbacks and call one of the exported add-bus helpers. The algorithm reports `I2C_FUNC_I2C | I2C_FUNC_SMBUS_EMUL`.

## Risks
Unhandled controller states return generic failures and can require reset. Clock calculation clamps invalid PCA9665 frequencies and maps PCA9564 legacy indices, so wrong `i2c_clock` values can silently select a fallback. The transfer loop relies on adapter wait callbacks reporting completion accurately.

## Test/Build Signals
`CONFIG_I2C_ALGOPCA` should build this object. Runtime signals include detection logs for PCA9564 or PCA9665, clock-frequency logs, successful `i2c_add_adapter()` or numbered registration, and correct error returns for NAK, arbitration loss, stuck SDA/SCL, and illegal bus states.
