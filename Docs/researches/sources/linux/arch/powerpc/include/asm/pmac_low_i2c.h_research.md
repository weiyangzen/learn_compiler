# Research: sources/linux/arch/powerpc/include/asm/pmac_low_i2c.h

## Purpose
Defines the low-level PowerMac I2C contract used to discover Apple platform buses from device tree data and to perform controller-specific transfers behind a common `pmac_i2c_bus` abstraction.

## Important APIs/data structures
The header exposes mode enums (`pmac_i2c_mode_*`), direction bits (`pmac_i2c_read`/`write`), bus type IDs (`keywest`, `pmu`, `smu`), and feature flags such as `pmac_i2c_can_largesub` and `pmac_i2c_multibus`. Core entry points are `pmac_i2c_find_bus()`, `pmac_i2c_get_dev_addr()`, metadata getters, adapter conversion helpers, and the transfer primitives `pmac_i2c_open()`, `pmac_i2c_setmode()`, `pmac_i2c_xfer()`, and `pmac_i2c_close()`.

## Control flow
Platform code initializes the subsystem with `pmac_i2c_init()`, resolves a bus from an OF node, derives the 7-bit device address with bus-number stripping when needed, opens the bus, selects a mode, performs a transfer, and closes the bus. Suspend and resume hooks let PMU/platform-function code quiesce and restore I2C state around sleep transitions.

## Dependencies
This is a kernel-only header and depends on PowerPC/Open Firmware device nodes plus Linux I2C adapter types supplied by includers. Real controller behavior lives in platform-specific PMU/SMU/Keywest implementations.

## Integration points
It is the bridge between PowerMac device-tree-described peripherals and Linux I2C adapter discovery. PowerMac platform functions and drivers that need direct controller access use the open/setmode/xfer path instead of generic SMBus-style helpers.

## Risks
The addressing rules are easy to misuse because multibus nodes encode bus information into `reg`, while transfer addresses expect the direction bit to be ORed in later. Mode selection and large subaddress support also vary by controller family, so a caller can issue a syntactically valid but unsupported transaction.

## Test/build signals
Build confidence comes from successful compilation of PowerMac kernel configurations that include both OF and I2C support. Runtime confidence requires bus discovery on Apple hardware, successful device address matching, working read/write transfers, and clean suspend/resume behavior.
