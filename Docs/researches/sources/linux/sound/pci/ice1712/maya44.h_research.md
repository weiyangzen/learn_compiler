# Research: sources/linux/sound/pci/ice1712/maya44.h

## Purpose
This header exposes ESI Maya44 identification metadata and the board table declaration.

## Important APIs/data structures
- `MAYA44_DEVICE_DESC` provides the device description fragment.
- `VT1724_SUBDEVICE_MAYA44` defines the Maya44 subvendor ID, `0x34315441`.
- `snd_vt1724_maya44_cards[]` declares the board table implemented by `maya44.c`.

## Control flow
The header has no executable flow. It enables `ice1724.c` to include the Maya44 board table in the common model-matching list.

## Dependencies
Consumers must already know `struct snd_ice1712_card_info`. The header itself only uses preprocessor guards and constants.

## Integration points
`ice1724.c` includes this header and uses the exported table in `card_tables[]`. The subvendor constant is consumed by the `maya44.c` registration entry.

## Risks
A mismatch between this header and `maya44.c` would break model matching or linkage. Since the header only supplies metadata, it does not protect against board-specific GPIO or codec behavior issues.

## Test/build signals
Successful compilation and matching a Maya44 board, or forcing the `"maya44"` model, are the main signals that this header's declarations are correct.
