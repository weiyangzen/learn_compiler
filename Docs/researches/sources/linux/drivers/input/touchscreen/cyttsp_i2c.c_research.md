# Research: sources/linux/drivers/input/touchscreen/cyttsp_i2c.c

## Purpose

This file is the I2C transport wrapper for the Cypress TTSP Gen3 core. It implements the `struct cyttsp_bus_ops` read/write callbacks using I2C transfers and delegates controller setup and input registration to `cyttsp_probe()`.

## Important APIs/Data Structures

- `cyttsp_i2c_read_block_data()` writes an 8-bit register offset and reads a block from an address derived from the I2C address plus the high register bit.
- `cyttsp_i2c_write_block_data()` formats the low register byte and payload into the shared transfer buffer.
- `cyttsp_i2c_bus_ops` advertises `BUS_I2C` and points to the transport callbacks.
- `cyttsp_i2c_probe()` checks I2C functionality and calls the core probe with a 128-byte transfer buffer.

## Control Flow

On I2C probe, the driver verifies `I2C_FUNC_I2C`, calls `cyttsp_probe(&cyttsp_i2c_bus_ops, ...)`, and stores the returned core pointer in client data. Core reads call the I2C callback, which performs a two-message transfer: write address byte, then read data. Core writes call the write callback, which copies address and payload into `xfer_buf` and performs a one-message transfer.

## Dependencies

- `cyttsp_core.h` for bus ops, core probe, and PM ops.
- I2C core and input bus type constants.
- OF compatibles `cypress,cy8ctma340` and `cypress,cy8ctst341`.

## Integration Points

- This file is thin transport glue for `cyttsp_core.c`; all input and power behavior is in the core.
- The I2C address high bit is overloaded with register address bit 8, matching the TTSP protocol.
- PM is delegated to `cyttsp_pm_ops`.

## Risks

- The 128-byte transfer buffer must cover all core writes plus address byte.
- Partial I2C transfers are converted to `-EIO`, but bus recovery is left to core retry loops.
- Protocol-specific address manipulation can misaddress devices if board data supplies an unexpected base address.

## Test/Build Signals

- Build signal: `module_i2c_driver(cyttsp_i2c_driver)` and the core symbol references must link.
- Probe signal: failure before core probe indicates missing raw I2C functionality.
- Runtime signal: any core bootloader, sysinfo, or touch read exercises these callbacks.
