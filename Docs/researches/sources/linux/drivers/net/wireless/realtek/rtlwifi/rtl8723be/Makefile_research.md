# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/rtl8723be/Makefile

## Purpose
This Makefile declares the object composition for the RTL8723BE PCI wireless driver and wires it to the kernel configuration symbol `CONFIG_RTL8723BE`.

## Important APIs/data structures
- `rtl8723be-objs` is the composite object list for `rtl8723be.o`.
- The listed compilation units are `dm.o`, `fw.o`, `hw.o`, `led.o`, `phy.o`, `pwrseq.o`, `rf.o`, `sw.o`, `table.o`, and `trx.o`.
- `obj-$(CONFIG_RTL8723BE) += rtl8723be.o` enables the module/built-in object when the Kconfig option is selected.

## Control flow
There is no runtime control flow. During kbuild, the object list controls which source files are compiled and linked into the final rtl8723be driver object.

## Dependencies
The file depends on Linux kbuild composite-object conventions. It assumes all listed `.c` files exist in the rtl8723be directory and that Kconfig defines `CONFIG_RTL8723BE`.

## Integration points
This file is the build integration point for the rtl8723be folder. It pulls dynamic management, firmware messaging, hardware setup, LED control, PHY/RF code, power sequencing, software registration, tables, and descriptor handling into one driver.

## Risks
Removing a listed object can produce missing symbols at link time or a driver that compiles without required runtime behavior. Adding source files without updating this list leaves code unused. The object order is usually not semantically important for C linking, but missing init/ops definitions from `sw.o`, `hw.o`, or `trx.o` would break driver registration.

## Test/build signals
The main signal is a kernel/module build with `CONFIG_RTL8723BE=m` or `y`. Link errors identify missing object coverage, while successful generation of `rtl8723be.o` confirms the declared object set is internally consistent.
