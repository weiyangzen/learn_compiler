# Research: sources/linux/sound/pci/ice1712/revo.h

## Purpose

`revo.h` declares the M-Audio Revolution/Audiophile board identities and GPIO bit assignments used by `revo.c` and the shared ICE1724 card table aggregation.

## Important APIs/Data Structures

- `REVO_DEVICE_DESC` contributes human-readable device descriptions for Revolution 7.1, Revolution 5.1, and Audiophile 192.
- `VT1724_SUBDEVICE_REVOLUTION71`, `VT1724_SUBDEVICE_REVOLUTION51`, and `VT1724_SUBDEVICE_AUDIOPHILE192` are the subvendor IDs used for board matching.
- `extern struct snd_ice1712_card_info snd_vt1724_revo_cards[]` exposes the board registration table.
- GPIO masks define clock/data/chip-select lines: `VT1724_REVO_CCLK`, `VT1724_REVO_CDIN`, `VT1724_REVO_CDOUT`, `VT1724_REVO_CS0` through `VT1724_REVO_CS3`, PT2258 I2C aliases, and `VT1724_REVO_MUTE`.

## Control Flow

This header has no executable flow. Its constants feed compile-time table construction and runtime switches in `revo.c`. The shared ICE1724 code uses `snd_vt1724_revo_cards[]`; selected entries then use the GPIO masks to initialize AKM codecs, PT2258 I2C, AK4114 S/PDIF, and board mute.

## Dependencies

The header assumes `struct snd_ice1712_card_info` is declared by the including ICE1712 core headers. It has no direct Linux include dependency of its own.

## Integration Points

It integrates the Revo family into the broader Envy24HT board list through the exported card-info array and device-description macro. The GPIO masks are the contract between board documentation and low-level GPIO manipulation in `revo.c`.

## Risks

Several GPIO bits have board-specific meanings: GPIO6/7 are PT2258 I2C on Revo 5.1 but chip-select lines on other boards. Changing masks or comments without matching `revo.c` can break codec programming or leave the board muted. `VT1724_REVO_MUTE` uses a high GPIO bit distinct from the low serial-control bits.

## Test/Build Signals

Build signals are successful inclusion from `revo.c` and the parent ICE1724 board-list compilation. Runtime validation is indirect: the correct subvendor entry must match, the expected model string must be exposed, and GPIO-driven codec/S/PDIF/PT2258 functions must work on each board variant.
