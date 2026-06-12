# Research: sources/linux/drivers/nvmem/qnap-mcu-eeprom.c

## Purpose
Exposes a 256-byte EEPROM behind a QNAP MCU command protocol as a read-only NVMEM device.

## Important APIs/data structures
`qnap_mcu_eeprom_read_block()` sends command `{0xf7, 0xa1, offset, bytes}` and validates that the reply echoes the command. `qnap_mcu_eeprom_read()` chunks reads into 32-byte blocks.

## Control flow
Probe obtains the parent `struct qnap_mcu`, fills an EEPROM-typed read-only byte-stride NVMEM config, and registers. Reads loop over requested bytes, limiting each MCU transaction to the empirical 32-byte block size.

## Dependencies
Depends on the QNAP MCU MFD API, NVMEM provider core, platform device parent data, and heap allocation for reply buffers.

## Integration points
The provider uses the parent OF node and `dev_name()` as its NVMEM identity, allowing cells under the MCU node to consume EEPROM data.

## Risks
The 256-byte size and 32-byte transaction limit are empirical. Echo mismatch reports `-EIO`. The command encodes offset and length as `u8`, matching the fixed 256-byte window.

## Test/build signals
Runtime failures are MCU command errors, allocation failure, or echo validation failure. Build depends on QNAP MCU headers being available.
