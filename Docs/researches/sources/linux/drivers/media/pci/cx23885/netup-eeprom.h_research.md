# Research: sources/linux/drivers/media/pci/cx23885/netup-eeprom.h

## Purpose
Defines the small data contract for NetUP EEPROM-derived card information and declares the EEPROM read helpers.

## Important APIs/data structures
- `struct netup_port_info` contains a six-byte `mac` address.
- `struct netup_card_info` contains two port records and one revision byte.
- `netup_eeprom_read()` reads a single EEPROM byte.
- `netup_get_card_info()` populates the aggregate card information structure.

## Control flow
The header has no runtime flow. It specifies that callers provide an `i2c_adapter` and, for aggregate reads, storage for a `netup_card_info`.

## Dependencies
Requires kernel integer types such as `u8` and the I2C adapter type to be available from prior includes or surrounding driver headers.

## Integration points
Used by NetUP-specific cx23885 board code and the `netup-eeprom.c` implementation. It isolates the EEPROM information shape from the rest of the card driver.

## Risks
The structure does not encode validity or error status. Callers must infer success from the implementation path or validate MAC/revision contents themselves.

## Test/build signals
Compilation validates type visibility. Functional validation depends on the implementation returning expected EEPROM contents for both ports and revision.
