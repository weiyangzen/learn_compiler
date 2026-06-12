# Research: sources/linux/sound/pci/ice1712/quartet.h

## Purpose
This header exposes Infrasonic Quartet board metadata and the exported board table declaration.

## Important APIs/data structures
- `QTET_DEVICE_DESC` contributes the device description string.
- `VT1724_SUBDEVICE_QTET` defines the Quartet subdevice ID, `0x30305349`.
- `snd_vt1724_qtet_cards[]` declares the board table implemented in `quartet.c`.

## Control flow
There is no executable flow. The common driver uses the declarations for model-table inclusion and subvendor matching.

## Dependencies
The header assumes the common `struct snd_ice1712_card_info` type is available to including C files. It otherwise contains only constants and guards.

## Integration points
`ice1724.c` includes this header and scans `snd_vt1724_qtet_cards`. The subdevice constant is used by `quartet.c` in its card-info entry.

## Risks
If the subdevice ID or table declaration diverges from `quartet.c`, the common driver will not match or link Quartet support. The header does not encode the board's complex clock/GPIO behavior; that remains in `quartet.c`.

## Test/build signals
Successful compilation and runtime matching of `"Infrasonic Quartet"` or forced `model=quartet` confirm this header's role.
