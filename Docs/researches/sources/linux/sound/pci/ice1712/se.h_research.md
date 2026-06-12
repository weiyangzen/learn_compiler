# Research: sources/linux/sound/pci/ice1712/se.h

## Purpose

`se.h` provides the ONKYO WAVIO SE board identifiers and exported registration symbol used by the Envy24HT card-selection code and `se.c`.

## Important APIs/Data Structures

- `SE_DEVICE_DESC` adds SE-90PCI and SE-200PCI descriptions to the compiled device list.
- `VT1724_SUBDEVICE_SE90PCI` and `VT1724_SUBDEVICE_SE200PCI` identify the two supported ONKYO boards.
- `extern struct snd_ice1712_card_info snd_vt1724_se_cards[]` exposes the board-info table implemented by `se.c`.

## Control Flow

This header has no runtime control flow. The subdevice constants are compared against EEPROM/subvendor data by `se.c` and the parent ICE1724 driver to select the right initialization and control-building paths.

## Dependencies

It depends only on a prior declaration of `struct snd_ice1712_card_info` from the including ICE1712 headers. It does not include Linux or ALSA headers directly.

## Integration Points

The header is the contract connecting ONKYO board support to the ICE1724 board registry. `SE_DEVICE_DESC` is intended for aggregate module/device descriptions, while `snd_vt1724_se_cards[]` provides the callback table.

## Risks

The SE-90PCI and SE-200PCI IDs are close in value; swapping them would select the wrong DAC/ADC counts and could drive nonexistent codec-control buses. Any change to the exported symbol name must be reflected in the parent board-list code.

## Test/Build Signals

Successful build of `se.c` and the parent ICE1724 registration code validates the declaration. Runtime confirmation comes from model matching, correct card names, and SE-200PCI-only mixer controls not appearing on SE-90PCI.
