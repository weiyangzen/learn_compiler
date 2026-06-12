# Research: sources/linux/drivers/pinctrl/cirrus/pinctrl-cs47l15.c

## Purpose
This file provides CS47L15-specific alternate-function pin-group data for the shared Madera pinctrl driver. It contains no runtime driver logic; it exports the chip descriptor consumed by `pinctrl-madera-core.c`.

## Important APIs/Data Structures
Static pin arrays define `aif1`, `aif2`, `aif3`, and `pdmspk1` groups. `cs47l15_pin_groups[]` packages those arrays as `struct madera_pin_groups`. The exported `const struct madera_pin_chip cs47l15_pin_chip` sets `n_pins = CS47L15_NUM_GPIOS`, points to the groups, and records the group count.

## Control Flow
At build/link time this object contributes `cs47l15_pin_chip` when selected by the Makefile. At runtime the Madera common probe chooses this descriptor for `CS47L15`, and the common group and mux callbacks expose these alternate-function groups before the generated single-pin GPIO groups.

## Dependencies
The file depends on `linux/mfd/madera/core.h` for `CS47L15_NUM_GPIOS` and on `pinctrl-madera.h` for descriptor types. It depends on the common Madera core for all registration and register programming.

## Integration Points
`pinctrl-madera-core.c` references `cs47l15_pin_chip` when `CONFIG_PINCTRL_CS47L15` is enabled. The Cirrus Makefile conditionally links this file into `pinctrl-madera.o`.

## Risks
Pin numbers are intentionally zero-indexed relative to datasheet numbering; changing them without preserving that convention would shift every mux assignment. Group names must match the common Madera mux-function names for alternate functions. Missing this object from the composite build makes CS47L15 pinctrl probe fail.

## Test/Build Signals
Build with `CONFIG_PINCTRL_MADERA=y` and `CONFIG_PINCTRL_CS47L15=y` should include `pinctrl-cs47l15.o`. Runtime signals are successful Madera probe for CS47L15 and visible groups `aif1`, `aif2`, `aif3`, and `pdmspk1`.
