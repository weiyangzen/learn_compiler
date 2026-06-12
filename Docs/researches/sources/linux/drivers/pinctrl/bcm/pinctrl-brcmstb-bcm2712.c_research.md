# Research: sources/linux/drivers/pinctrl/bcm/pinctrl-brcmstb-bcm2712.c

## Purpose
This file supplies BCM2712-specific pin, register, and function data for the generic Broadcom STB-style pinctrl core. It supports C0 and D0 revisions and separate main GPIO versus always-on GPIO/SGPIO controllers.

## Important APIs/Data Structures
`enum bcm2712_funcs` and `bcm2712_func_names` define the function namespace. `BRCMSTB_PIN()` creates per-pin function-selector tables with eight alternate entries and a four-bit selector mask. The file declares pin register arrays for C0/D0 main and AON controllers, pin descriptor arrays, function arrays, pinctrl descriptors, GPIO ranges, and four `struct brcmstb_pdata` instances consumed by the shared brcmstb probe.

## Control Flow
The local `bcm2712_pinctrl_probe()` simply calls `brcmstb_pinctrl_probe()`. OF match data selects one of the four pdata blocks: `brcm,bcm2712c0-pinctrl`, `brcm,bcm2712c0-aon-pinctrl`, `brcm,bcm2712d0-pinctrl`, or `brcm,bcm2712d0-aon-pinctrl`. The shared core then uses the selected tables to register pinctrl, groups, GPIO ranges, mux ops, and pull configuration.

## Dependencies
The file depends on `pinctrl-brcmstb.h` for packed mux/pad register descriptors, GPIO/AON pin macros, `brcmstb_pdata`, and the exported probe. It also depends on Linux pinctrl descriptors and OF match-data dispatch.

## Integration Points
This is the BCM2712 data provider for `pinctrl-brcmstb.c`. Pinctrl consumers see GPIO-style one-pin groups and function names from the BCM2712 namespace. GPIO ranges identify which pin numbers can be requested through GPIO consumers in the main or AON domains.

## Risks
Most risk is table accuracy: mux bits, pad bits, function selector order, revision-specific pins, and AON/SGPIO numbering must all match the hardware. `BRCMSTB_PIN()` uses compound-literal function arrays; the static table initialization must remain valid for the lifetime of the driver. C0 and D0 data are similar enough that copy/paste mistakes can silently expose the wrong function set.

## Test/Build Signals
The driver registers with `module_platform_driver(bcm2712_pinctrl_driver)` and exports an OF module table. Build coverage should verify compatibility with the brcmstb header/core interfaces. Runtime signals include successful probe for all four compatible strings, correct function names in pinctrl debug output, and working pull/mux operations on both main and AON controllers.
