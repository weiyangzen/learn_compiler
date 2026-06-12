# Research: sources/linux/include/linux/via_i2c.h

## Purpose
Declares VIA framebuffer I2C adapter state and helper functions for DDC and panel/control communication. It ties VIA display ports to bit-banged I2C adapters.

## Important APIs/Data Structures
Defines `via_i2c_stuff` with `i2c_adapter`, `i2c_algo_bit_data`, and I/O port fields. Exports byte and block read/write helpers, adapter lookup by `viafb_i2c_adap`, and VIA framebuffer I2C init/exit functions.

## Control Flow
VIA display code initializes I2C adapters, finds an adapter for a given display path, reads or writes indexed device registers over I2C, and tears down adapters during driver exit.

## Dependencies
Includes `linux/i2c.h` and `linux/i2c-algo-bit.h`; the adapter enum comes from `via-core.h` in consuming code. It depends on bit-banged I2C operations and VIA-specific GPIO/register access implemented elsewhere.

## Integration Points
Used by VIA framebuffer DDC probing, monitor detection, panel control, and other display auxiliary-device communication.

## Risks
Bit-banged timing and port selection must match hardware or DDC will fail. Adapter lookup can return NULL and must be checked. Multi-byte operations need bounds and error propagation.

## Test/Build Signals
Build signals are VIA framebuffer I2C code compilation. Runtime validation includes adapter registration, EDID reads, byte and block transfers, failure handling for absent devices, and clean exit.
