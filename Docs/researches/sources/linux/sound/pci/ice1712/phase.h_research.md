# Research: sources/linux/sound/pci/ice1712/phase.h

## Purpose
This header defines PHASE-family device descriptions, subvendor IDs, the board table declaration, and PHASE 28 GPIO bit assignments.

## Important APIs/data structures
- `PHASE_DEVICE_DESC` lists PHASE 22, PHASE 28, and TS22 names.
- `VT1724_SUBDEVICE_PHASE22`, `VT1724_SUBDEVICE_PHASE28`, and `VT1724_SUBDEVICE_TS22` identify supported boards.
- `snd_vt1724_phase_cards[]` declares the board table.
- `PHASE28_SPI_MISO`, `PHASE28_WM_RESET`, `PHASE28_SPI_CLK`, `PHASE28_SPI_MOSI`, `PHASE28_WM_RW`, `PHASE28_AC97_*`, `PHASE28_DIGITAL_SEL1`, `PHASE28_HP_SEL`, and `PHASE28_WM_CS` describe GPIO wiring used by `phase.c`.

## Control flow
There is no executable control flow. The constants are consumed during common-driver model matching and PHASE 28 codec/GPIO programming.

## Dependencies
The header relies on consumers including shared ICE1712 structures. Its GPIO definitions are tightly coupled to PHASE 28 hardware wiring and to `phase28_spi_write()` in `phase.c`.

## Integration points
`ice1724.c` includes the header to reference `snd_vt1724_phase_cards`. `phase.c` uses the GPIO constants for WM8770 reset, SPI writes, headphone selection, and AC97-related control pins.

## Risks
Wrong GPIO bit definitions can mute, reset, or misprogram the codec. The header covers multiple boards, but only PHASE 28 uses the detailed GPIO map; changes must not assume the PHASE 22/TS22 hardware has the same GPIO width or wiring.

## Test/build signals
Successful compilation verifies the table declaration and GPIO names used by `phase.c`. Runtime signals are correct model matching for all three subdevices and functioning PHASE 28 SPI codec initialization.
