# Research: sources/linux/drivers/pinctrl/cirrus/pinctrl-cs47l35.c

## Purpose
This file supplies CS47L35-specific alternate-function group data for the shared Madera pinctrl driver. It describes codec pin groupings for AIF, MIF, and PDM speaker functions.

## Important APIs/Data Structures
Static arrays define `aif1`, `aif2`, `aif3`, `mif1`, and `pdmspk1` pin groups. `cs47l35_pin_groups[]` stores names, pin arrays, and counts as `struct madera_pin_groups`. `cs47l35_pin_chip` exports the total GPIO count and group table to the common core.

## Control Flow
The file has no probe path. When linked into `pinctrl-madera.o`, `pinctrl-madera-core.c` selects `cs47l35_pin_chip` for `CS47L35` devices and uses its group table in group enumeration, alt-function muxing, and group pinconf application.

## Dependencies
It depends on Madera MFD core constants and the `pinctrl-madera.h` descriptor contract. Register operations and pinctrl callbacks are entirely provided by the common Madera core.

## Integration Points
The Makefile appends this object when `CONFIG_PINCTRL_CS47L35=y`. The exported chip descriptor is referenced by the common probe under the same config guard.

## Risks
The `mif1` group spans non-contiguous pins `{ 6, 15 }`, so assumptions that groups are contiguous would break this chip. Group names must stay aligned with common Madera function names. Zero-indexing relative to datasheet pins is a documented convention and should not be changed casually.

## Test/Build Signals
Build should include this object when CS47L35 support is selected. Runtime validation is successful Madera pinctrl probe for CS47L35 and correct group pin listings for non-contiguous `mif1` plus AIF and speaker groups.
