# Research: sources/linux/drivers/net/wireless/realtek/rtl818x/rtl8187/Makefile

## Purpose
This Makefile defines the build composition for the RTL8187 USB wireless driver.

## Important APIs/Data Structures
The build object aggregate is `rtl8187-objs := dev.o rtl8225.o leds.o rfkill.o`. The module is attached to `obj-$(CONFIG_RTL8187) += rtl8187.o`. The file also adds `ccflags-y += -I $(src)/..` so rtl8187 sources can include the shared rtl818x header one directory up.

## Control Flow
Kbuild expands the object list into a linked `rtl8187.o` when `CONFIG_RTL8187` is enabled. The include flag affects compilation of each object in this directory.

## Dependencies
This build file depends on the Kbuild system and the listed source files: `dev.c`, `rtl8225.c`, `leds.c`, and `rfkill.c`. The parent include path is required for `rtl818x.h`.

## Integration Points
The module entry point is in `dev.c` through `module_usb_driver()`. RF support comes from `rtl8225.o`; LED and RF-kill support are linked into the same module, with LED code internally guarded by `CONFIG_RTL8187_LEDS`.

## Risks
Removing an object from `rtl8187-objs` would break feature integration or unresolved symbols. The unconditional inclusion of `leds.o` is safe only because its content is guarded by config, but its header contracts must remain compatible. The parent include path is required for shared hardware definitions.

## Test/Build Signals
The primary signal is kernel build success for `CONFIG_RTL8187=m` or built-in. A linked module should contain USB probe/disconnect, RF operations, RF-kill polling, and optional LED support depending on configuration.
