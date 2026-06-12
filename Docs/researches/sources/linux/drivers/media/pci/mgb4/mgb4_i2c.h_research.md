# Research: sources/linux/drivers/media/pci/mgb4/mgb4_i2c.h

## Purpose
`mgb4_i2c.h` defines the MGB4 I2C client wrapper and register-configuration helper types.

## Important APIs/Data Structures
It defines `struct mgb4_i2c_client` containing an `i2c_client` and address width, and `struct mgb4_i2c_kv` containing register, mask, and value fields. It declares init/free, byte read/write, masked byte write, and table configuration helpers.

## Control Flow
Callers create a wrapper around a board-info address, use byte or table operations during device setup or sysfs updates, then unregister the client on teardown.

## Dependencies
It depends on Linux I2C types and is consumed by core, VIN, VOUT, and sysfs code.

## Integration Points
The header abstracts 8-bit FPDL3 and 16-bit GMSL serializer/deserializer register access behind one API.

## Risks
Mask semantics require callers to provide correct masks for read-modify-write. Lifetime is tied to the underlying adapter from `mgb4_core.c`.

## Test/Build Signals
Compile-time signal is correct use by serializer/deserializer setup. Runtime signal is reliable I2C register access across module variants.
