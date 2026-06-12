# Research: sources/linux/sound/pci/ice1712/stac946x.h

## Purpose

`stac946x.h` defines STAC946x codec register addresses used by the Waveterminal 192M driver. It centralizes symbolic names for reset, status, volume, general-purpose, audio-port, clocking, powerdown, revision, and address-control registers.

## Important APIs/Data Structures

- Register constants include `STAC946X_RESET`, `STAC946X_STATUS`, `STAC946X_MASTER_VOLUME`, per-channel DAC volumes, `STAC946X_MIC_L_VOLUME`, `STAC946X_MIC_R_VOLUME`, `STAC946X_GENERAL_PURPOSE`, `STAC946X_AUDIO_PORT_CONTROL`, `STAC946X_MASTER_CLOCKING`, and powerdown/address registers.
- There are no functions or data structures; the header is purely a register map.

## Control Flow

No code executes from this header. `wtm.c` uses the constants to compose I2C reads and writes for mixer controls and rate-change handling.

## Dependencies

The header has no external include dependency beyond the C preprocessor. It assumes consumers know the STAC946x register bit semantics.

## Integration Points

The primary integration point in this file set is `wtm.c`, where the constants map ALSA controls to STAC9460/STAC9460_2 I2C register operations. It can also serve any future ICE1712 board driver using the same codec family.

## Risks

Only register addresses are named, not bit masks. Consumers must still manually encode mute, gain, selector, and clock bits, which increases the chance of preserving or overwriting the wrong bits. Any incorrect address definition would redirect mixer writes to unrelated codec functions.

## Test/Build Signals

Build validation is inclusion by `wtm.c`. Runtime validation is indirect: WTM mixer controls must affect the expected master/channel/ADC registers, and rate changes must update `STAC946X_MASTER_CLOCKING` without corrupting volume or mute bits.
