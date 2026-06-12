# Research: sources/linux/drivers/media/pci/mantis/mantis_ioc.c

## Purpose
`mantis_ioc.c` provides miscellaneous Mantis I/O control helpers: EEPROM MAC reads, GPIO bit manipulation, and transport stream routing between HIF and CAM paths.

## Important APIs/Data Structures
Exports are `mantis_get_mac`, `mantis_gpio_set_bits`, and `mantis_stream_control`. Internal `read_eeprom_bytes` performs a two-message I2C EEPROM read from address `0x50`.

## Control Flow
`mantis_get_mac` reads six bytes at EEPROM offset `0x08` and logs them. `mantis_gpio_set_bits` updates `MANTIS_GPIF_ADDR` bit state and writes `MANTIS_GPIF_DOUT`. `mantis_stream_control` toggles `MANTIS_BYPASS` in `MANTIS_CONTROL` to select `STREAM_TO_HIF` or `STREAM_TO_CAM`.

## Dependencies
It depends on the Linux I2C core, Mantis common state, and register definitions.

## Integration Points
Probe reads EEPROM after I2C init. DVB frontend power/reset helpers use GPIO bit control. Probe initially routes stream to HIF; CAM/CA code may switch routing.

## Risks
`mantis_get_mac` logs the MAC but does not copy it into `mantis->mac_address`, so consumers expecting stored state would not find it here. GPIO operations assume `bitpos` is valid for the board config.

## Test/Build Signals
Runtime signals include successful EEPROM read, correct frontend power/reset behavior, and stream routing that allows DVB/CA operation.
