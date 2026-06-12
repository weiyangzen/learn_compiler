# Research: sources/linux/sound/pci/ice1712/vt1720_mobo.h

## Purpose

`vt1720_mobo.h` declares the supported VT1720 motherboard descriptions, subdevice IDs, and exported card-info table for `vt1720_mobo.c`.

## Important APIs/Data Structures

- `VT1720_MOBO_DEVICE_DESC` lists Albatron K8X800 Pro II, Chaintech ZNF3-150, Chaintech ZNF3-250, Chaintech 9CJS, and Shuttle SN25P.
- `VT1720_SUBDEVICE_K8X800`, `VT1720_SUBDEVICE_ZNF3_150`, `VT1720_SUBDEVICE_ZNF3_250`, `VT1720_SUBDEVICE_9CJS`, and `VT1720_SUBDEVICE_SN25P` are match keys.
- `extern struct snd_ice1712_card_info snd_vt1720_mobo_cards[]` exposes the registration entries.

## Control Flow

The header contains no runtime logic. Its constants guide the parent driver's subvendor match and the switchless table definitions in `vt1720_mobo.c`.

## Dependencies

It relies on the including translation unit to know `struct snd_ice1712_card_info`. There are no direct include dependencies.

## Integration Points

The board description macro and card table declaration integrate VT1720 motherboard support into the ICE1724 board registry. The subdevice IDs must align with the entries in `snd_vt1720_mobo_cards[]`.

## Risks

Wrong subdevice constants would prevent matching or attach K8X800-style initialization to the wrong motherboard. Because the implementation shares one init path across all boards, header-level ID mistakes can be difficult to diagnose from control differences.

## Test/Build Signals

Build signals are successful inclusion by `vt1720_mobo.c` and the parent board registry. Runtime signals include correct model/card names for all five IDs and stable AC-link audio with the synthetic EEPROM data.
