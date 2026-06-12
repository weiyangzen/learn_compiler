# Research: sources/linux/sound/pci/ice1712/prodigy_hifi.h

## Purpose
This header exposes board description metadata and subdevice IDs for the Prodigy HiFi family and Fortissimo IV.

## Important APIs/data structures
- `PRODIGY_HIFI_DEVICE_DESC` lists Audiotrak Prodigy 7.1 HIFI, Audiotrak Prodigy HD2, and Hercules Fortissimo IV.
- `VT1724_SUBDEVICE_PRODIGY_HIFI`, `VT1724_SUBDEVICE_PRODIGY_HD2`, and `VT1724_SUBDEVICE_FORTISSIMO4` define supported subdevice IDs.
- `snd_vt1724_prodigy_hifi_cards[]` declares the board table implemented in `prodigy_hifi.c`.

## Control flow
The header has no executable logic. It enables common-driver model matching and board-specific compilation.

## Dependencies
Consumers need the shared `struct snd_ice1712_card_info` definition. The constants must stay aligned with the board table entries in `prodigy_hifi.c`.

## Integration points
`ice1724.c` includes this header and scans `snd_vt1724_prodigy_hifi_cards`. The subdevice IDs select different initialization paths for WM8776/WM8766 or AK4396-based hardware.

## Risks
Wrong subdevice IDs would route a board to the wrong codec initialization path. The description string includes multiple boards, so it should remain synchronized with the exported table.

## Test/build signals
Successful compilation and correct detection of `"prodigy71hifi"`, `"prodigyhd2"`, or `"fortissimo4"` models validate this header's integration.
