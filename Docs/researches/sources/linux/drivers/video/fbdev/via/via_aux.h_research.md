# Research: sources/linux/drivers/video/fbdev/via/via_aux.h

## Purpose
`via_aux.h` defines the lightweight auxiliary-device framework used to probe and track display-side I2C devices for the VIA fbdev driver.

## Important APIs/Data Structures
`struct via_aux_bus` stores an `i2c_adapter` and driver list. `struct via_aux_drv` stores list linkage, bus, I2C address, name, private data, optional cleanup, and optional preferred-mode callback. Inline helpers `via_aux_add()` and `via_aux_read()` allocate/copy driver registrations and perform register-indexed I2C reads.

## Control Flow
The inline add helper clones a temporary driver descriptor and appends it to the bus list. The read helper sends a one-byte register address write followed by an I2C read and returns success only when both messages transfer.

## Dependencies
It includes Linux list, I2C, and fbdev headers. Memory allocation uses `kmalloc_obj`, which must be available from the broader kernel helper set.

## Integration Points
`via_aux.c` uses this header for bus lifetime and calls the declared probe functions. All device-specific aux probe files construct temporary `via_aux_drv` values and call `via_aux_add()` after ID matching.

## Risks
`via_aux_add()` shallow-copies `data`, so callers must ensure private allocations and cleanup callbacks match ownership. `via_aux_read()` assumes register-indexed devices and 7-bit addresses already stored in `drv->addr`.

## Test/Build Signals
Compile catches missing probe definitions and I2C type issues. Runtime tests should verify each discovered aux driver is freed cleanly and that EDID preferred-mode data survives until `via_aux_free()`.
