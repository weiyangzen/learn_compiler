# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/btcoexist/halbt_precomp.h

## Purpose
`halbt_precomp.h` is the central precompiled-style include header for rtlwifi Bluetooth coexistence implementation files. It pulls in rtlwifi core headers, the coexistence output/source layer, chip-specific coexistence headers, defines the bus interface identity used by this code, and provides legacy `BIT0` through `BIT31` constants.

## Important APIs/Data Structures
The file does not declare functions or structs directly. Its important definitions are `RT_PCI_INTERFACE`, `RT_USB_INTERFACE`, `RT_SDIO_INTERFACE`, and `DEV_BUS_TYPE`, currently set to `RT_PCI_INTERFACE`. It includes local shared headers `wifi.h`, `efuse.h`, `base.h`, `regd.h`, `cam.h`, `ps.h`, and `pci.h`, plus coexistence headers `halbtcoutsrc.h`, `halbtc8192e2ant.h`, `halbtc8723b1ant.h`, `halbtc8723b2ant.h`, `halbtc8821a2ant.h`, and `halbtc8821a1ant.h`.

The `BIT0` to `BIT31` constants are literal 32-bit masks used by imported Realtek-style coexistence code that may not use the kernel `BIT()` macro.

## Control Flow
There is no runtime control flow. Inclusion order is the control mechanism: common rtlwifi types are made available first, then the coexistence source interface, then chip-specific coexistence declarations, followed by bit-mask compatibility macros.

## Dependencies
This header depends on the parent rtlwifi header layout and the coexistence headers listed above. It also assumes coexistence code is built in a PCI-oriented configuration because `DEV_BUS_TYPE` is hard-coded to `RT_PCI_INTERFACE`.

## Integration Points
`halbt_precomp.h` is intended to be included by the coexistence `.c` files listed in the btcoexist Makefile. Through `base.h` and `ps.h`, it connects coexistence algorithms to rtlwifi power-save and packet-handling behavior. Through chip-specific headers, it exposes per-chip one-antenna and two-antenna coexistence algorithm entry points.

## Risks
The hard-coded `DEV_BUS_TYPE` can be a maintenance hazard if the same coexistence sources are reused for USB or SDIO variants. The legacy `BIT0` names can collide with other definitions if include order changes. Because this header broadly includes many rtlwifi internals, edits can increase rebuild scope or introduce circular include dependencies.

## Test/Build Signals
The immediate signal is successful compilation of all `btcoexist-objs`. Broader validation should include building every rtlwifi chip that selects `RTLBTCOEXIST` and runtime tests with Bluetooth coexistence events, especially C2H BT info handling, special packet notification, LPS interaction, and AMPDU policy changes.
