# Research: sources/linux/include/linux/i2c-algo-pca.h

## Purpose
This header defines the I2C algorithm interface and register constants for NXP PCA9564/PCA9665-style I2C controller chips.

## Important APIs/Data Structures
Constants identify supported chips, PCA9564 and PCA9665 registers, PCA9665 indirect registers, bus modes, and control bits such as acknowledge, enable, start, stop, serial interrupt, and clock rate. `struct pca_i2c_bus_settings` stores mode, SCL low/high periods, and clock frequency. `struct i2c_algo_pca_data` supplies private data plus register read/write, completion wait, reset, requested clock, chip type, and computed bus settings. Registration APIs are `i2c_pca_add_bus()` and `i2c_pca_add_numbered_bus()`.

## Control Flow
A controller driver provides register access callbacks and chip/clock configuration. The PCA algorithm programs control registers, waits for serial interrupt/completion through the supplied callback, and uses reset support when needed. PCA9564 uses predefined clock encodings, while PCA9665 can use desired clock frequency and bus timing settings.

## Dependencies
It relies on I2C core adapter definitions through users including it with `linux/i2c.h` context, and on low-level platform drivers for actual register I/O.

## Integration Points
It integrates with PCA9564/PCA9665 host controller drivers and the I2C core as an adapter algorithm.

## Risks
Wrong chip selection changes register interpretation. Clock values must match the supported chip: PCA9564 has fixed encodings, PCA9665 uses timing registers. Completion waits and reset callbacks are hardware-specific and can hang transfers if implemented incorrectly.

## Test/Build Signals
Build PCA adapter drivers and test both numbered and dynamic adapter registration. Runtime signals include bus speed programming, start/stop sequencing, interrupt completion, reset recovery, and multi-message transfers.
