# Research: sources/linux/drivers/i2c/i2c-boardinfo.c

## Purpose
This file stores statically declared I2C device descriptions for board files. It lets early platform initialization reserve bus numbers and predeclare I2C clients that will be instantiated later when the matching adapter registers.

## Important APIs and Data Structures
The file exports `__i2c_board_lock`, `__i2c_board_list`, and `__i2c_first_dynamic_bus_num` for I2C core use. Its public function is `i2c_register_board_info()`, which stores `struct i2c_devinfo` entries containing a bus number and copied `struct i2c_board_info`.

## Control Flow
`i2c_register_board_info()` takes the board-info write semaphore, advances `__i2c_first_dynamic_bus_num` past the requested static bus number, then allocates one `i2c_devinfo` per descriptor and appends it to `__i2c_board_list`. If resources are present, it duplicates the resource array before storing the entry. It releases the lock and returns the first allocation error or zero.

## Dependencies
The file depends on the I2C core's internal `struct i2c_devinfo`, Linux list handling, read/write semaphores, allocation helpers, and optional firmware/property data embedded in board info.

## Integration Points
The exported symbols are intended only for the I2C core, which later consumes the list while registering adapters. The function is used by board-specific init code before adapter drivers register.

## Risks
Only the `resources` array is deep-copied; embedded pointers in `platform_data`, properties, or callbacks remain caller-owned, as documented. Partial allocation failure leaves already added entries in the global list. Incorrect bus numbers can reserve dynamic numbering ranges unexpectedly.

## Test and Build Signals
Build requires I2C core internals and export support. Runtime validation should confirm static bus-number reservation, resource duplication, list insertion under lock, zero-length reservation behavior, and later client instantiation by the adapter registration path.
