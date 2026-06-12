# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_eeprom.c

## Purpose
This file implements common I2C EEPROM read/write helpers for AMDGPU components that need board-resident nonvolatile data, especially FRU or RAS-related EEPROM consumers. It handles 19-bit EEPROM addressing, page-bounded writes, transfer splitting, and adapter quirk limits.

## Important APIs and Data Structures
The exported local APIs are `amdgpu_eeprom_read()` and `amdgpu_eeprom_write()`. Internally, `__amdgpu_eeprom_xfer()` builds two-message I2C transactions with a two-byte offset prefix, while `amdgpu_eeprom_xfer()` enforces `i2c_adapter_quirks` maximum read/write lengths. Constants define 256-byte write pages and two-byte offset fields.

## Control Flow
Callers pass an I2C adapter, EEPROM memory address, buffer, and byte count. Reads are chunked by adapter maximum read length or `U16_MAX`; writes are additionally clipped so a transfer never crosses the EEPROM write-page boundary. Each low-level transaction sends the address bytes then reads or writes payload bytes. Writes sleep for 10 ms after each page fragment to allow the device internal write cycle.

## Dependencies
The code depends on Linux I2C core (`i2c_transfer`, `struct i2c_msg`, adapter quirks), scheduler sleep, device logging, and AMDGPU utility macros included through `amdgpu.h`.

## Integration Points
FRU EEPROM parsing calls `amdgpu_eeprom_read()` to retrieve IPMI common headers and product areas. Any future AMDGPU EEPROM writer should use `amdgpu_eeprom_write()` so page boundaries and adapter transfer limits are honored consistently.

## Risks
Address construction is device-specific: mistakes in high address bits target the wrong EEPROM segment or chip-enable slot. Writes rely on fixed sleep rather than ACK polling, so they are conservative but slow. If adapter quirk limits include the offset bytes incorrectly or are too small, operations fail with `-EINVAL`. Partial successful transfers return byte counts, so callers must distinguish short I/O from success.

## Test and Build Signals
Build coverage comes from AMDGPU with I2C support. Runtime signals include successful FRU reads, absence of short-read errors in dmesg, correct behavior on adapters with and without `max_read_len`/`max_write_len`, and write tests limited to controlled hardware because EEPROM writes are persistent.
