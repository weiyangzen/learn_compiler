# Research: sources/linux/arch/powerpc/platforms/pasemi/misc.c

## Purpose
Registers miscellaneous board devices on PA Semi systems, specifically I2C child devices described under PA Semi adapters. It is a small device-instantiation helper for non-discoverable peripherals.

## Important APIs/Data Structures
Defines `struct i2c_driver_device`, a small static table of compatible strings to I2C device types, `find_i2c_driver()`, and `pasemi_register_i2c_devices()`. The file uses `struct i2c_board_info` to populate devices from OF child nodes.

## Control Flow
At init, the code scans for PA Semi I2C adapter PCI devices, walks the child OF nodes of each corresponding adapter node, translates compatible strings and `reg` properties into `i2c_board_info`, and registers those devices through the I2C core. It performs basic validity checks on address size and supported compatibles along the way.

## Dependencies
Depends on PCI enumeration, OF node structure, the I2C core, and the static mapping table of known compatibles. It is intentionally narrow and board-specific.

## Integration Points
Runs as part of PA Semi platform initialization to make downstream I2C devices appear without standalone discovery logic. It complements the rest of the platform by filling in peripheral devices that the generic PCI or OF population path does not instantiate automatically.

## Risks
The mapping table is closed and static, so unsupported compatibles are simply ignored unless explicitly added. Incorrect `reg` interpretation or child-node assumptions can create missing or misaddressed I2C devices that are hard to diagnose later.

## Test/Build Signals
Build signal is successful linkage against PCI, OF, and I2C support. Runtime signal is appearance of the expected I2C clients on PA Semi systems and absence of registration errors for malformed OF child nodes.
