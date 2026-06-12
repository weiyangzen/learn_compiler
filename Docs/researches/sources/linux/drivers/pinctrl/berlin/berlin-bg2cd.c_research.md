# Research: sources/linux/drivers/pinctrl/berlin/berlin-bg2cd.c

## Purpose
This file supplies the Berlin BG2CD SoC-specific pinmux tables and platform-driver binding. It describes BG2CD SoC and system-manager pin groups and delegates all runtime pinctrl behavior to the shared Berlin core.

## Important APIs/Data Structures
`berlin2cd_soc_pinctrl_groups[]` and `berlin2cd_sysmgr_pinctrl_groups[]` are arrays of `struct berlin_desc_group` created with the Berlin descriptor macros. Descriptor wrappers `berlin2cd_soc_pinctrl_data` and `berlin2cd_sysmgr_pinctrl_data` provide group pointers and counts. `berlin2cd_pinctrl_match[]` associates `marvell,berlin2cd-soc-pinctrl` and `marvell,berlin2cd-system-pinctrl` with the correct descriptor.

## Control Flow
The platform probe reads match data from the device, then calls `berlin_pinctrl_probe()`. The shared core obtains the parent syscon regmap, builds the function list from these groups, and registers the pinctrl device. `builtin_platform_driver()` makes the driver built-in.

## Dependencies
The file depends on `berlin.h`, the common `berlin.c` implementation, OF match data, and platform-driver registration. It does not map registers directly.

## Integration Points
Device-tree pinctrl nodes select this driver by compatible string. Pinctrl state names must match the group and function strings encoded in the descriptor arrays. The Makefile includes this object under `CONFIG_PINCTRL_BERLIN_BG2CD`.

## Risks
The dense descriptor tables are the only source of hardware mux truth. Wrong bit widths, offsets, or mux values can affect unrelated pins. Since the core builds functions dynamically from group descriptors, typos in function names can create unintended distinct functions or break expected state references.

## Test/Build Signals
Build with `CONFIG_PINCTRL_BERLIN_BG2CD` should compile `berlin-bg2cd.o` and `berlin.o`. Runtime signals include successful registration for both compatible strings and device-tree states resolving all referenced BG2CD groups and functions.
