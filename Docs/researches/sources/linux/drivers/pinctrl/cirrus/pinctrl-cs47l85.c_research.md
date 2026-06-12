# Research: sources/linux/drivers/pinctrl/cirrus/pinctrl-cs47l85.c

## Purpose
This file defines CS47L85/WM1840 alternate-function pin groups for the Madera shared pinctrl driver. It covers MIF, AIF, DMIC, and two PDM speaker groups across up to forty GPIO pins.

## Important APIs/Data Structures
The file declares pin arrays for `mif1`, `mif2`, `mif3`, `aif1` through `aif4`, `dmic4`, `dmic5`, `dmic6`, `pdmspk1`, and `pdmspk2`. `cs47l85_pin_groups[]` packages these as `struct madera_pin_groups`. The exported `cs47l85_pin_chip` supplies `CS47L85_NUM_GPIOS`, group pointer, and group count.

## Control Flow
There is no local runtime flow. The common Madera probe selects this descriptor for `CS47L85` and `WM1840` device types when the config symbol is enabled. Common callbacks then use these groups for alternate-function muxing and group-level pin configuration.

## Dependencies
The file depends on Madera MFD constants and `pinctrl-madera.h`. It is linked into the Madera composite object by the Cirrus Makefile when `CONFIG_PINCTRL_CS47L85=y`.

## Integration Points
`pinctrl-madera-core.c` references `cs47l85_pin_chip` for both CS47L85 and WM1840. Function/group names must match entries in the common `madera_mux_funcs[]` table so alternate functions resolve.

## Risks
Speaker groups are interleaved (`pdmspk1` uses pins 36 and 38, `pdmspk2` uses 37 and 39), making off-by-one or contiguity mistakes likely. The high pin count must not exceed the shared `madera_pins[]` table size. Missing the object at link time prevents probe for CS47L85/WM1840.

## Test/Build Signals
Build with CS47L85 Madera support should include `pinctrl-cs47l85.o`. Runtime signals are successful probe for CS47L85/WM1840 and correct exposure of all MIF/AIF/DMIC/PDM speaker groups.
