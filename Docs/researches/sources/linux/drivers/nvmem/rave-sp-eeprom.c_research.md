# Research: sources/linux/drivers/nvmem/rave-sp-eeprom.c

## Purpose
Implements read/write NVMEM access to EEPROM devices connected through a RAVE SP controller protocol.

## Important APIs/data structures
Enums define read/write operations and small/big command header sizes. `struct rave_sp_eeprom_page` models protocol responses. `struct rave_sp_eeprom` stores parent controller, mutex, address, header size, and device.

## Control flow
Probe reads `reg` as EEPROM address and size, validates maximum size, chooses 4- or 5-byte headers, initializes mutex, then registers byte-stride NVMEM. Accesses lock the device, split arbitrary offsets into page-boundary chunks, perform read-modify-write for partial writes, format protocol commands, call `rave_sp_exec()`, and validate response type/success.

## Dependencies
Depends on the RAVE SP MFD API, OF properties, mutexes, sizes constants, and NVMEM provider core.

## Integration points
Matches `zii,rave-sp-eeprom`; optional `zii,eeprom-name` supplies the NVMEM provider name. Legacy fixed cells are supported.

## Risks
Partial writes require a successful pre-read. Page numbering is limited to two bytes by the protocol. Protocol type mismatch returns `-EPROTO`; device-level failure returns `-EIO`.

## Test/build signals
Probe logs invalid `reg` or excessive size. Runtime test signals include page boundary behavior, partial write preservation, and protocol success flag handling.
