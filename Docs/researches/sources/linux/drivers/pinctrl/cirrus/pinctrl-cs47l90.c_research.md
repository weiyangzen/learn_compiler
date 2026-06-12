# Research: sources/linux/drivers/pinctrl/cirrus/pinctrl-cs47l90.c

## Purpose
This file provides CS47L90/CS47L91 alternate-function group data for the Madera common pinctrl driver. It describes MIF, AIF, DMIC, and PDM speaker pin assignments.

## Important APIs/Data Structures
Static arrays define `mif1`, `mif2`, `mif3`, `aif1` through `aif4`, `dmic3`, `dmic4`, `dmic5`, and `pdmspk1`. `cs47l90_pin_groups[]` packages those arrays, and exported `cs47l90_pin_chip` provides `CS47L90_NUM_GPIOS`, group table, and group count.

## Control Flow
The common Madera probe selects this descriptor for `CS47L90` and `CS47L91` when `CONFIG_PINCTRL_CS47L90` is enabled. Common callbacks enumerate groups, perform alternate-function muxing by matching group names, and apply pinconf over group pins.

## Dependencies
The file depends on Madera MFD core constants and `pinctrl-madera.h`. It has no direct register access and relies on `pinctrl-madera-core.c` for all runtime behavior.

## Integration Points
The Cirrus Makefile links this object into `pinctrl-madera.o` under `CONFIG_PINCTRL_CS47L90`. The group names align with common Madera mux-function names such as `aif1`, `mif1`, `dmic3`, and `pdmspk1`.

## Risks
The DMIC group numbering differs from CS47L85, using `dmic3`, `dmic4`, and `dmic5`; copying tables between chips can easily introduce wrong group names. The descriptor assumes zero-indexed pin numbering. Missing config/object linkage causes common probe to return `-ENODEV` for CS47L90/91.

## Test/Build Signals
Build should include `pinctrl-cs47l90.o` when CS47L90 support is enabled. Runtime validation includes successful Madera pinctrl probe for CS47L90/91 and visible groups matching the descriptor list.
