# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/btcoexist/Makefile

## Purpose
The `btcoexist/Makefile` builds the rtlwifi Bluetooth coexistence support object when `CONFIG_RTLBTCOEXIST` is enabled. It aggregates per-chip coexistence algorithms and a common output/source layer into one `btcoexist.o`.

## Important APIs/Data Structures
The build object list `btcoexist-objs` includes `halbtc8192e2ant.o`, `halbtc8723b1ant.o`, `halbtc8723b2ant.o`, `halbtc8821a1ant.o`, `halbtc8821a2ant.o`, `halbtcoutsrc.o`, and `rtl_btc.o`. The final Kbuild hook is `obj-$(CONFIG_RTLBTCOEXIST) += btcoexist.o`.

## Control Flow
Kbuild composes `btcoexist.o` from the listed object files only when the Kconfig symbol is selected. The symbol is selected by Realtek devices that need coexistence support, so those chip drivers can call into the common coexistence operation table at runtime.

## Dependencies
The Makefile depends on the sibling rtlwifi Kconfig symbol `RTLBTCOEXIST` and the presence of the listed source files. It also depends on Kbuild object aggregation rules.

## Integration Points
The object is built through the parent rtlwifi `Makefile` entry `obj-$(CONFIG_RTLBTCOEXIST) += btcoexist/`. It integrates with `base.c` through Bluetooth coexistence hooks used for special packet notification, periodic coexistence work, RX AMPDU policy, BT info C2H messages, and LPS control checks.

## Risks
If a coexistence algorithm object is omitted, affected chip variants may link without required handlers or behave incorrectly around shared Wi-Fi/Bluetooth antenna scenarios. Adding a new chip algorithm requires both object inclusion here and Kconfig/chip code that selects and calls it. Because all listed objects are linked into one module object, duplicate symbols or inconsistent shared definitions will surface at link time.

## Test/Build Signals
Build `CONFIG_RTLBTCOEXIST=m` and as built-in to verify object aggregation. Runtime validation needs a coexistence-capable Realtek device with active Bluetooth traffic, checking that Wi-Fi association, DHCP/EAPOL, AMPDU behavior, C2H BT info notifications, and periodic coexistence adjustments still work.
