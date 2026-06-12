# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/rtl8723ae/Makefile

## Purpose
This Makefile defines the object composition for the `rtl8723ae` kernel module and wires it to `CONFIG_RTL8723AE`.

## Important APIs/Data Structures
- `rtl8723ae-objs` lists all compilation units included in the linked module: dynamic management, firmware, Bluetooth coexistence, hardware, LED, PHY, power sequence, RF, software glue, tables, and TRX.
- `obj-$(CONFIG_RTL8723AE) += rtl8723ae.o` connects the module to Kbuild configuration.

## Control Flow
There is no runtime control flow. Kbuild expands the object list, compiles the listed `.c` files, and links them into `rtl8723ae.o` when the config symbol is enabled.

## Dependencies
The Makefile depends on the Linux kernel Kbuild system and on every listed object file existing in the same directory.

## Integration Points
This file determines whether `dm.c`, `fw.c`, `hal_btc.c`, and `hal_bt_coexist.c` are part of the same module as the rest of the RTL8723AE driver. It is the build-level integration point for all chip-local source files.

## Risks
Removing or misspelling an object silently drops functionality at link time or causes unresolved symbols. Bluetooth coexistence code depends on both `hal_btc.o` and `hal_bt_coexist.o`; omitting either breaks exported cross-calls.

## Test/Build Signals
The main signal is a successful kernel/module build with `CONFIG_RTL8723AE=m` or `y`. Link errors identify missing objects or unresolved cross-file APIs.
