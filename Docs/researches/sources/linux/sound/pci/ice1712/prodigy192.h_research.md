# Research: sources/linux/sound/pci/ice1712/prodigy192.h

## Purpose
This header defines Prodigy 192 board metadata, STAC9460 I2C address, MI/ODI/O GPIO wiring, and the exported board table.

## Important APIs/data structures
- `PRODIGY192_DEVICE_DESC` contributes the board description string.
- `PRODIGY192_STAC9460_ADDR` is the STAC codec I2C address.
- `VT1724_SUBDEVICE_PRODIGY192VE` identifies the Prodigy 192 VE subdevice.
- `VT1724_PRODIGY192_CS`, `CCLK`, `CDOUT`, and `CDIN` define AK4114 4-wire GPIO pins.
- `snd_vt1724_prodigy192_cards[]` declares the board table.

## Control flow
The header has no runtime flow. It supplies constants for `prodigy192.c` and the table declaration consumed by `ice1724.c`.

## Dependencies
The GPIO constants are coupled to the Prodigy 192 MI/ODI/O hardware layout and the bitbang routines in `prodigy192.c`. The exported table type comes from common ICE1712 headers.

## Integration points
`ice1724.c` includes this header and scans `snd_vt1724_prodigy192_cards`. `prodigy192.c` uses the address and GPIO constants for codec and optional S/PDIF receiver access.

## Risks
Incorrect GPIO constants would break AK4114 add-on detection and input switching. A wrong STAC address would make all codec mixer controls ineffective. The subdevice constant must stay synchronized with the registration entry.

## Test/build signals
Successful compilation validates the declaration surface. Runtime signals include Prodigy 192 model matching and successful STAC9460 register access, with optional MI/ODI/O AK4114 communication if the add-on is installed.
