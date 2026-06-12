# Research: sources/linux/drivers/i2c/i2c-stub.c

## Purpose

This module creates a virtual SMBus adapter with configurable fake chips. It is used to emulate simple register-based I2C/SMBus devices for development and testing without hardware.

## Important APIs/Data Structures

- Module parameters include `chip_addr`, `functionality`, `bank_reg`, `bank_mask`, `bank_start`, and `bank_end`.
- `struct stub_chip` stores a current register pointer, 256 word registers, SMBus block data list, and optional banked-register storage.
- `struct smbus_block_data` tracks SMBus block command data by command byte.
- `stub_xfer` is the adapter's SMBus transfer implementation.
- `smbus_algorithm` advertises functionality through `stub_func` and routes transfers to `stub_xfer`.
- `stub_adapter` is registered as a synthetic adapter named `SMBus stub driver`.

## Control Flow

- Module init validates at least one configured chip address, verifies addresses are in the valid 7-bit range, allocates all chip state, initializes block lists, optionally allocates banked ranges, and registers the adapter.
- `stub_xfer` selects the configured chip by address and emulates SMBus quick, byte, byte-data, word-data, I2C block, and SMBus block data operations.
- Byte writes update the current pointer; byte reads return from the pointer and increment it.
- Byte-data writes can update the active bank selector when the configured bank register is written.
- SMBus block reads require a prior block write for that command so the driver knows the block length.
- Module exit unregisters the adapter and frees chip and bank storage.

## Dependencies

- I2C core adapter registration and SMBus algorithm interfaces.
- Kernel module-parameter support and list management.
- Dynamic allocation for per-chip and optional banked state.

## Integration Points

- Client drivers and userspace tools see the stub as a normal SMBus adapter and can instantiate clients at configured fake chip addresses.
- Functionality bits can be restricted or expanded at runtime through the writable `functionality` module parameter.
- Banked-register parameters model devices whose register windows change based on a selector register.

## Risks

- There is no hardware-level timing or electrical behavior; this only validates software protocol use.
- Block reads without prior block writes return `-EOPNOTSUPP`.
- Bank-mask handling assumes contiguous mask bits.
- I2C block operations ignore banked ranges by design.
- The default functionality excludes SMBus block data unless explicitly enabled.

## Test/Build Signals

- Build signal: compiles as an I2C test module with SMBus algorithm support.
- Runtime signal: loading with `chip_addr=0xNN` creates an adapter and logs virtual chip addresses.
- Functional signal: SMBus byte/word/block reads return values previously written to the fake register state.
- Negative signal: missing `chip_addr` returns `-ENODEV`, invalid addresses return `-EINVAL`, and unsupported commands return `-EOPNOTSUPP`.
