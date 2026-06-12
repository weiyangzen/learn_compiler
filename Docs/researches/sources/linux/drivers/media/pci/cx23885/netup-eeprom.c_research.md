# Research: sources/linux/drivers/media/pci/cx23885/netup-eeprom.c

## Purpose
Reads the 24LC02 EEPROM on a NetUP Dual DVB-S2 CI card to obtain board revision and two MAC addresses.

## Important APIs/data structures
- `EEPROM_I2C_ADDR` is fixed at `0x50`.
- `netup_eeprom_read(struct i2c_adapter *i2c_adap, u8 addr)` performs a one-byte addressed EEPROM read.
- `netup_get_card_info(struct i2c_adapter *i2c_adap, struct netup_card_info *cinfo)` fills `rev` and both `port[].mac` arrays declared in the companion header.

## Control flow
`netup_eeprom_read` builds a two-message I2C transfer: first it writes the EEPROM byte offset, then it reads one byte from the same device. It returns the byte value on success and `-1` after logging if the transfer does not complete as two messages. `netup_get_card_info` reads byte 63 as revision, bytes 64-69 as port 0 MAC, and bytes 70-75 as port 1 MAC.

## Dependencies
Depends on `cx23885.h`, `netup-eeprom.h`, and Linux I2C message/transfer support. It also uses `pr_err` for error logging.

## Integration points
Board setup code can call `netup_get_card_info` with the card's EEPROM I2C adapter, then use the populated card information for MAC assignment or board identification. The helper keeps the EEPROM layout knowledge local to the NetUP support files.

## Risks
Read failures become `-1`, which is copied into unsigned `u8` fields by `netup_get_card_info`; this can yield `0xff` revision/MAC bytes without a structured error return. There is no retry or checksum validation. The function assumes the EEPROM is at address `0x50` and that the layout offsets are stable.

## Test/build signals
Build requires I2C APIs and the NetUP structures. Runtime signals are absence of `eeprom i2c read error` logs and sane revision/MAC values from offsets 63-75.
