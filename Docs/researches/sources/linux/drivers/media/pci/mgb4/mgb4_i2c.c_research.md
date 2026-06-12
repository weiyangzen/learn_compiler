# Research: sources/linux/drivers/media/pci/mgb4/mgb4_i2c.c

## Purpose
`mgb4_i2c.c` unifies serializer/deserializer I2C access for MGB4 modules that use either 8-bit or 16-bit register addressing.

## Important APIs/Data Structures
Exports include `mgb4_i2c_init`, `mgb4_i2c_free`, `mgb4_i2c_read_byte`, `mgb4_i2c_write_byte`, `mgb4_i2c_mask_byte`, and `mgb4_i2c_configure`. Internal helpers `read_r16` and `write_r16` implement 16-bit register transactions with raw `i2c_transfer`.

## Control Flow
Init creates an I2C client on an existing adapter and records address width. Reads/writes use SMBus byte data for 8-bit devices or explicit two-byte register addressing for wider devices. Masked writes read-modify-write unless the mask is full. Configure iterates a table of register/mask/value entries and stops on first error.

## Dependencies
It depends on Linux I2C client APIs and local `mgb4_i2c.h` types.

## Integration Points
Core uses it to read the extender module version; VIN/VOUT serializer/deserializer setup and sysfs controls use it for chip configuration.

## Risks
`write_r16` supports only small payloads fitting its fixed buffer. Incorrect address-size selection causes all register access to fail or touch wrong addresses.

## Test/Build Signals
Runtime signals include successful module-version reads and serializer/deserializer configuration for FPDL3/GMSL devices.
