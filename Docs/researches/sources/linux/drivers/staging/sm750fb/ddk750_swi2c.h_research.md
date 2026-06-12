# Research: sources/linux/drivers/staging/sm750fb/ddk750_swi2c.h

## Purpose
`ddk750_swi2c.h` declares the software I2C interface used by the SM750 framebuffer DDK code. It defines default GPIO pins and exposes register-level read/write helpers for simple I2C slave access.

## Important APIs/Data Structures
The file defines `DEFAULT_I2C_SCL` as GPIO 30 and `DEFAULT_I2C_SDA` as GPIO 31. It declares `sm750_sw_i2c_init(unsigned char clk_gpio, unsigned char data_gpio)`, `sm750_sw_i2c_read_reg(unsigned char addr, unsigned char reg)`, and `sm750_sw_i2c_write_reg(unsigned char addr, unsigned char reg, unsigned char data)`.

## Control Flow
This header has no runtime control flow. It documents the expected call sequence: initialize GPIO-backed I2C first, then perform slave register reads or writes. The implementation in `ddk750_swi2c.c` supplies start/stop, byte transfer, and ACK handling.

## Dependencies
Consumers need the SM750 DDK MMIO environment provided by the implementation. The header itself has no Linux include dependencies beyond basic C types already available in the including file.

## Integration Points
`sm750_hw.c` includes this interface indirectly through the DDK headers and uses it during SM750LE initialization to detect and configure a CH7301 DVI transmitter. The default GPIO values are also the initial static values in `ddk750_swi2c.c`.

## Risks
The API is minimal and does not model bus ownership, locking, multi-byte transfers, retries, or detailed error reporting. `sm750_sw_i2c_read_reg()` returns an unsigned byte, so it cannot distinguish a read failure from valid data. Callers must know whether slave addresses should be passed in shifted write-address form, as the implementation uses `addr` and `addr + 1`.

## Test/Build Signals
Compilation catches declaration and prototype mismatches between callers and `ddk750_swi2c.c`. Runtime validation depends on successful use by SM750LE hardware initialization, especially reading a known DVI-chip register and applying configuration without I2C write failures.
