# Research: sources/linux/sound/pci/ice1712/pontis.h

## Purpose
This header exposes Pontis MS300 board metadata and the VT1720 Pontis card table declaration.

## Important APIs/data structures
- `PONTIS_DEVICE_DESC` contributes the device description string.
- `VT1720_SUBDEVICE_PONTIS_MS300` defines a dummy ID used for Pontis MS300 matching.
- `snd_vt1720_pontis_cards[]` declares the table implemented by `pontis.c`.

## Control flow
There is no executable flow. The common driver includes the header and scans the declared table during EEPROM/model matching.

## Dependencies
The header relies on the common `struct snd_ice1712_card_info` definition being available to consumers. It otherwise contains only constants and an include guard.

## Integration points
`ice1724.c` adds `snd_vt1720_pontis_cards` to `card_tables[]`. The dummy subdevice ID must align with the Pontis entry in `pontis.c`, especially when a board lacks valid EEPROM data and may require forced model selection.

## Risks
Because the ID is explicitly dummy, automatic detection may be less robust than for boards with real subvendor IDs. A mismatch between this header and `pontis.c` would prevent forced-model registration from reaching the correct initialization path.

## Test/build signals
Successful compilation confirms the table declaration. Runtime confirmation is a Pontis board reaching `pontis_init()` and exposing the `"ms300"` model controls.
