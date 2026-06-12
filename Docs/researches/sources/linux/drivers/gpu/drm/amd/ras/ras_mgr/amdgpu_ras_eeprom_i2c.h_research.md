# Research: sources/linux/drivers/gpu/drm/amd/ras/ras_mgr/amdgpu_ras_eeprom_i2c.h

## Purpose

This header exposes the AMDGPU I2C EEPROM backend for rascore RAS table storage. It lets the manager configuration install an AMDGPU-specific `struct ras_eeprom_sys_func`.

## Important APIs/Data Structures

- Declares `extern const struct ras_eeprom_sys_func amdgpu_ras_eeprom_i2c_sys_func`.
- Includes `ras.h` to make `struct ras_eeprom_sys_func` visible.

## Control Flow

- There is no executable logic in the header.
- Manager initialization includes this header and assigns `amdgpu_ras_eeprom_i2c_sys_func` into `ras_eeprom_config`.

## Dependencies

- Depends on rascore's `struct ras_eeprom_sys_func` definition from `ras.h`.
- The exported symbol is implemented in `amdgpu_ras_eeprom_i2c.c`.

## Integration Points

- Used by `amdgpu_ras_mgr.c` when populating EEPROM configuration.
- Indirectly connects rascore EEPROM code to AMDGPU's PM I2C adapter and VBIOS address discovery.

## Risks

- If this header is included without linking `amdgpu_ras_eeprom_i2c.o`, the exported symbol will be unresolved.
- The header has no fallback backend; manager code must decide when I2C EEPROM support is valid.

## Test/Build Signals

- Build signal: manager code compiles and links with `amdgpu_ras_eeprom_i2c_sys_func`.
- Runtime signal: rascore can call the configured EEPROM backend without null function pointers.
