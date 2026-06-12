# Research: sources/linux/drivers/gpu/drm/loongson/lsdc_i2c.h

## Purpose
Declares the Loongson display-controller bit-banged I2C state and creation API.

## Important APIs/Data Structures
Defines `struct lsdc_i2c` with `i2c_adapter`, `i2c_algo_bit_data`, DRM device pointer, MMIO direction/data register pointers, and SDA/SCL pin masks. Exposes `lsdc_create_i2c_chan()`.

## Control Flow
No runtime control flow is present.

## Dependencies
Depends on Linux I2C and I2C algobit headers. It forward declares `struct lsdc_display_pipe`.

## Integration Points
Included by `lsdc_drv.h` and implemented by `lsdc_i2c.c`; output code receives the resulting adapter through display pipe setup.

## Risks
Consumers should not manipulate `struct lsdc_i2c` fields directly outside the bit-bang implementation because pin direction semantics are hardware-specific.

## Test/Build Signals
Compile-time signal is display pipe state carrying DDC adapters. Runtime signal is connector mode probing through these adapters.
