# Research: sources/linux/drivers/pinctrl/cirrus/pinctrl-cs47l92.c

## Purpose
This file defines CS47L92-family alternate-function groups for the Madera shared pinctrl driver. It covers AIF1-AIF3 and one PDM speaker group for CS42L92, CS47L92, CS47L93-style devices selected by the common core.

## Important APIs/Data Structures
Static arrays define `pdmspk1`, `aif1`, `aif2`, and `aif3` pins. `cs47l92_pin_groups[]` wraps them as `struct madera_pin_groups`. `cs47l92_pin_chip` exports `CS47L92_NUM_GPIOS`, the group table, and its count.

## Control Flow
This file contributes only data. The Madera common probe picks `cs47l92_pin_chip` for `CS42L92`, `CS47L92`, and `CS47L93` when the matching config is enabled. Runtime enumeration and mux programming are handled by common Madera callbacks.

## Dependencies
It depends on Madera MFD core constants and the descriptor contract in `pinctrl-madera.h`. It is conditionally linked into the Madera composite object by the Makefile.

## Integration Points
`pinctrl-madera-core.c` references `cs47l92_pin_chip` under `CONFIG_PINCTRL_CS47L92`. Device-tree pinctrl states use group names matching the common Madera mux functions.

## Risks
This chip's groups start at pin 2 for speaker and pin 4 for AIF1, so assuming all alternate functions start at GPIO1 would be wrong. Probe support for three Madera device types depends on this one descriptor. As with other Madera tables, pin numbers are zero-indexed relative to datasheet numbering.

## Test/Build Signals
Build with `CONFIG_PINCTRL_CS47L92=y` should link this object. Runtime validation is successful Madera probe for CS42L92/CS47L92/CS47L93 and correct enumeration of `aif1`, `aif2`, `aif3`, and `pdmspk1`.
