# Research: sources/linux/drivers/pinctrl/bcm/pinctrl-brcmstb.c

## Purpose
This file implements the shared pinctrl, pinmux, and pinconf logic for Broadcom STB-style GPIO pin controllers. It is data-driven by `struct brcmstb_pdata` supplied by SoC files such as the BCM2712 driver.

## Important APIs/Data Structures
`struct brcmstb_pinctrl` stores the mapped register base, copied pinctrl descriptor, packed pin register descriptors, per-pin function tables, function names, GPIO groups, GPIO range, and the function-select lock. `brcmstb_pinctrl_fsel_get()` and `brcmstb_pinctrl_fsel_set()` translate between logical function IDs and hardware selector fields. Pinconf helpers read/write two-bit pull fields encoded by `PAD_BIT()`.

## Control Flow
`brcmstb_pinctrl_probe()` fetches OF match data, allocates state, maps resource 0, copies the SoC descriptor, installs shared pinctrl/pinmux/pinconf ops, builds one group name per pin, registers pinctrl, and adds the supplied GPIO range. Pinmux set/free and GPIO request paths call `brcmstb_pinctrl_fsel_set()`, usually forcing released pins back to the SoC's GPIO function. Pinconf get/set maps generic bias options to `BRCMSTB_PULL_NONE`, `BRCMSTB_PULL_DOWN`, or `BRCMSTB_PULL_UP`.

## Dependencies
The core depends on `pinctrl-brcmstb.h`, OF match data, MMIO accessors, pinctrl/pinmux/pinconf core APIs, and spinlock protection for shared function and pull registers. It expects the SoC data arrays to be indexed by pin number and to provide valid function names up to `func_count`.

## Integration Points
SoC-specific modules call the exported `brcmstb_pinctrl_probe()`. Pinctrl consumers interact through one-pin groups whose names come from pin descriptors. GPIO integration is by `pinctrl_add_gpio_range()` using the SoC-supplied range. The pinconf path accepts generic bias DT properties through `pinconf_generic_dt_node_to_map_all`.

## Risks
Function selector conversion is subtle: callers can pass either a hardware selector value or a logical function ID that must be searched in the per-pin function array. Invalid packed mux/pad bits from pdata can cause wrong register writes. Pins without mux bits or pad bits must reject unsupported operations cleanly. Pull and mux writes share a single lock, so future changes should preserve register-update serialization.

## Test/Build Signals
The file exports `brcmstb_pinctrl_probe`, so linked SoC drivers provide build coverage. Runtime signals include successful `devm_of_iomap()`, pinctrl registration, GPIO range addition, accurate debug output from `pin_dbg_show`, and correct generic bias handling including `-EINVAL` for pins with `PAD_BIT_INVALID`.
