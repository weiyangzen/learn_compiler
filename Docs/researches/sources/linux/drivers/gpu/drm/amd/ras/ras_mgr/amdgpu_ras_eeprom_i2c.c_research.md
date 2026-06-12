# Research: sources/linux/drivers/gpu/drm/amd/ras/ras_mgr/amdgpu_ras_eeprom_i2c.c

## Purpose

This file adapts rascore EEPROM access to AMDGPU's I2C-backed RAS EEPROM. It discovers the EEPROM base address from VBIOS or IP-version defaults and implements paged I2C transfers for RAS table reads and writes.

## Important APIs/Data Structures

- `amdgpu_ras_eeprom_i2c_sys_func` exports `ras_eeprom_i2c_xfer()` and `ras_eeprom_i2c_config()` through `struct ras_eeprom_sys_func`.
- `ras_eeprom_i2c_config()` updates `ras_core->ras_eeprom.i2c_address`.
- `ras_eeprom_i2c_xfer()` performs read or write transactions using `struct i2c_msg` and `i2c_transfer()`.
- `EEPROM_I2C_MADDR_0`, `EEPROM_I2C_MADDR_4`, `MAKE_I2C_ADDR()`, `EEPROM_PAGE_SIZE`, and `EEPROM_OFFSET_SIZE` encode the EEPROM addressing and page-write model.

## Control Flow

- Configuration first asks VBIOS for a RAS ROM address via `amdgpu_atomfirmware_ras_rom_addr()`. When present, it normalizes the wire-format address to a 19-bit EEPROM memory address.
- If VBIOS lacks an address, selected MP1 13.0.x versions default the RAS table to offset `0x40000`; other devices return `-ENODATA`.
- Transfer loops chunk writes so they do not cross 256-byte EEPROM page boundaries; reads can use larger chunks capped by `U16_MAX`.
- Each chunk sends a two-byte EEPROM offset message followed by either a read or data write message; writes sleep 10 ms for the EEPROM self-timed write cycle.

## Dependencies

- Depends on AMDGPU device identity, atom firmware helpers, MP1 IP-version detection, the rascore EEPROM control state, and Linux I2C APIs.
- Requires `ras_core->ras_eeprom.i2c_adapter` to be initialized by manager config.
- Uses EEPROM device-address conventions described in the file comments.

## Integration Points

- `amdgpu_ras_mgr_init_eeprom_config()` installs this file's `amdgpu_ras_eeprom_i2c_sys_func` into rascore configuration.
- rascore EEPROM code calls this backend for physical RAS table reads/writes when firmware EEPROM support is not used.
- The implementation shares the AMDGPU PM I2C bus selected in `adev->pm.ras_eeprom_i2c_bus`.

## Risks

- Address normalization is hardware-specific; incorrect VBIOS or fallback address handling can read/write the wrong EEPROM region.
- Write transfers must respect page boundaries and write-cycle timing or data can wrap within a page or be lost.
- `i2c_transfer()` returning fewer than two messages ends the loop; callers must interpret short byte counts correctly.
- The TODO around acknowledge polling means writes use a conservative fixed sleep and may be slower than necessary.

## Test/Build Signals

- Build signal: links against AMDGPU atom firmware helpers and Linux I2C support.
- Runtime signal: rascore EEPROM initialization finds an address and reads/writes RAS table records successfully.
- Failure signal: `-ENODATA`, short I2C transfer counts, or persistent bad-page table read failures point to missing EEPROM config or bus/address issues.
