# Research: sources/linux/sound/pci/ice1712/juli.h

## Purpose
This header exposes the ESI Juli@ board descriptor metadata to the shared VT1724 driver.

## Important APIs/data structures
- `JULI_DEVICE_DESC` contributes the device description string used by the broader driver module.
- `VT1724_SUBDEVICE_JULI` defines the Juli@ subvendor ID, `0x31305345`.
- `snd_vt1724_juli_cards[]` is declared as the exported board table implemented in `juli.c`.

## Control flow
There is no runtime control flow in the header. Its declarations allow `ice1724.c` to include the Juli@ table in `card_tables[]`, where EEPROM subvendor matching or forced model selection reaches the board-specific initialization callbacks.

## Dependencies
The header depends on the shared definition of `struct snd_ice1712_card_info` from the common ICE1712/VT1724 headers included by consumers. It has only an include guard and constants.

## Integration points
`ice1724.c` includes this header and references `snd_vt1724_juli_cards`. The subdevice constant must match the registration entry in `juli.c` and any EEPROM/subsystem ID seen by hardware.

## Risks
If the subdevice ID or exported table name diverges from `juli.c`, the common driver will fail to match or link the Juli@ support. The description macro is compile-time metadata only, so it does not validate runtime behavior.

## Test/build signals
The primary signal is successful compilation and linkage of `ice1724.c` with `juli.c`. Runtime matching of a Juli@ board or forced `model=juli` confirms the header's exported ID/table contract is consistent.
