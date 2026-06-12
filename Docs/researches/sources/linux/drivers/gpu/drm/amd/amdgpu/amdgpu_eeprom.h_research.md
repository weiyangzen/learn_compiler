# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_eeprom.h

## Purpose
This header declares AMDGPU's common I2C EEPROM access helpers. It provides a small interface for board-data readers and writers without exposing transfer chunking or EEPROM addressing mechanics.

## Important APIs and Data Structures
The two declarations are `amdgpu_eeprom_read(struct i2c_adapter *, u32, u8 *, u32)` and `amdgpu_eeprom_write(struct i2c_adapter *, u32, u8 *, u32)`. Both use an encoded EEPROM memory address, a byte buffer, and a byte count. The only external type required directly is `struct i2c_adapter` from `<linux/i2c.h>`.

## Control Flow
The header has no runtime flow. Consumers include it, call read/write helpers, and receive either a byte count or negative errno from the implementation.

## Dependencies
It depends on Linux I2C declarations and integer types. The implementation depends on AMDGPU core headers, but the public helper surface is intentionally independent of `struct amdgpu_device`.

## Integration Points
`amdgpu_fru_eeprom.c` uses this header to parse server-card FRU data. The same interface can be reused by RAS or manufacturing-data paths that already have an initialized AMDGPU-managed I2C adapter.

## Risks
Because the API accepts raw EEPROM addresses and mutable buffers, callers are responsible for choosing a supported address range and write safety. The return contract is byte count rather than strict zero/nonzero success, so callers must check for exact expected lengths.

## Test and Build Signals
Compilation of FRU EEPROM support validates the header. Runtime confirmation is visible through successful sysfs FRU fields and lack of adapter-quirk or short-transfer errors from the implementation.
