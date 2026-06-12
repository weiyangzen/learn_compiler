# Research: sources/linux/drivers/pinctrl/berlin/berlin-bg2q.c

## Purpose
This file defines Berlin BG2Q pinmux descriptor tables for SoC, AV-oriented, and system-manager groups. It provides compatible-string bindings that route each register bank to the common Berlin pinctrl implementation.

## Important APIs/Data Structures
The key arrays are `berlin2q_soc_pinctrl_groups[]` and `berlin2q_sysmgr_pinctrl_groups[]`, with many `G`, `GAV`, and `GSM` groups. `berlin2q_soc_pinctrl_data` and `berlin2q_sysmgr_pinctrl_data` wrap these as `struct berlin_pinctrl_desc`. `berlin2q_pinctrl_match[]` maps `marvell,berlin2q-soc-pinctrl` and `marvell,berlin2q-system-pinctrl` to descriptors.

## Control Flow
Probe obtains the descriptor through `device_get_match_data()` and calls `berlin_pinctrl_probe()`. The shared core reads function/group data from the selected descriptor, allocates function-to-group mappings, and registers the pinctrl device against the syscon parent regmap.

## Dependencies
This file depends on the Berlin descriptor macros and probe helper from `berlin.h`/`berlin.c`, OF platform matching, and Kbuild selection via `CONFIG_PINCTRL_BERLIN_BG2Q`.

## Integration Points
The group and function strings are consumed by BG2Q device-tree pinctrl states. The syscon parent supplies the regmap used by common mux writes. The Makefile links this descriptor file beside the common `berlin.o` core.

## Risks
BG2Q has a large table surface with repeated function names across groups, increasing risk of copy/paste errors in mux values or group bit positions. Dynamic function aggregation in the core assumes string equality is intentional. The SoC/system compatible split must match the real register block selected by the device tree.

## Test/Build Signals
Build signal is `berlin-bg2q.o` under `CONFIG_PINCTRL_BERLIN_BG2Q`. Runtime signals are successful probe of the BG2Q compatible nodes, debugfs showing expected function-to-group lists, and pinctrl state application for representative `G`, `GAV`, and `GSM` groups.
