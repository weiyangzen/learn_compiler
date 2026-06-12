# Research: sources/linux/sound/pci/ice1712/aureon.h

## Purpose

This header defines Terratec Aureon and AudioTrak Prodigy ICE1724 board identifiers, device-description fragments, the external Aureon card-info array, and GPIO bit assignments used by `aureon.c` for SPI, AC97/Xilinx control, S/PDIF receiver selection, headphone amplifier selection, and Prodigy LT/XT variants.

## Important APIs/Data Structures

- `AUREON_DEVICE_DESC` expands to device-description fragments for Aureon 5.1 Sky, Aureon 7.1 Space, Aureon 7.1 Universe, Prodigy 7.1, Prodigy 7.1 LT, and Prodigy 7.1 XT.
- `VT1724_SUBDEVICE_*` macros define subvendor IDs for all supported Aureon/Prodigy variants.
- `extern struct snd_ice1712_card_info snd_vt1724_aureon_cards[];` exposes the board-info table implemented by `aureon.c`.
- `AUREON_*` GPIO bits define CS8415 chip select, SPI MISO/MOSI/CLK, WM reset/read-write/chip select, AC97 reset/address/data/commit lines, digital select, headphone select, and an AC97 data mask.
- `PRODIGY_*` GPIO bits define the alternate WM chip-select, SPI MOSI/CLK, and headphone-select pins used by Prodigy LT/XT boards.

## Control Flow

This header has no runtime control flow. It supplies constants to `aureon.c`, where card matching, GPIO bit-banging, reset sequencing, and mixer-control behavior are implemented.

## Dependencies

The header requires `struct snd_ice1712_card_info` to be visible to code that includes it. Otherwise it is preprocessor-only and guarded by `__SOUND_AUREON_H`.

## Integration Points

- `aureon.c` consumes all subvendor and GPIO constants.
- Device-description aggregation in ICE1724 board registration can consume `AUREON_DEVICE_DESC`.
- The card-info array declaration connects this board family to the wider ICE1724 core.

## Risks

- GPIO constants encode board wiring. A wrong bit affects low-level SPI, AC97, reset, or headphone routing across all controls using that pin.
- Prodigy LT/XT have alternate SPI/headphone pins, so code must branch consistently on subvendor when reading and writing those pins.
- The device-description macro is a string-fragment list; formatting mistakes can affect module device descriptions.

## Test/Build Signals

- Build validation is successful compilation of `aureon.c` with this header and successful symbol resolution of `snd_vt1724_aureon_cards`.
- Runtime validation is indirect: correct subvendor matching, successful WM/CS8415/AC97 GPIO transactions, and functional controls for both Aureon and Prodigy pin mappings.
