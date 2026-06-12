# Research: sources/linux/drivers/net/ethernet/dec/tulip/Makefile

## Purpose

This Makefile describes how the Tulip-family Ethernet drivers are compiled, including standalone modules and the multipart generic `tulip` module.

## Important APIs and Data Structures

The key kbuild assignments are `obj-$(CONFIG_PCMCIA_XIRCOM)`, `obj-$(CONFIG_DM9102)`, `obj-$(CONFIG_WINBOND_840)`, `obj-$(CONFIG_DE2104X)`, `obj-$(CONFIG_TULIP)`, and `obj-$(CONFIG_ULI526X)`.

The multipart object list `tulip-objs` combines `eeprom.o`, `interrupt.o`, `media.o`, `timer.o`, `tulip_core.o`, `21142.o`, `pnic.o`, and `pnic2.o` into `tulip.o`. `ccflags-$(CONFIG_NET_TULIP) := -DDEBUG` adds a compile define across this subtree when enabled.

## Control Flow

There is no runtime flow. Build flow maps Kconfig symbols to object files. Enabling the generic Tulip driver builds the multipart object from the listed components, while enabling Davicom DM9102 builds `dmfe.o` separately.

## Dependencies

All input symbols are defined in `dec/tulip/Kconfig`, which is sourced through the parent DEC Kconfig file. The source files in this work item are a subset of the multipart and standalone objects listed here.

## Integration Points

`21142.c`, `eeprom.c`, and `interrupt.c` are integrated into `tulip.o` through `tulip-objs`. `de2104x.c` builds as `de2104x.o`; `dmfe.c` builds as `dmfe.o`.

## Risks

The `-DDEBUG` flag applies broadly when `CONFIG_NET_TULIP` is set, which can alter conditional debugging code in legacy drivers. Multipart ordering matters for symbol resolution only at link time; missing an object from `tulip-objs` would break internal Tulip helper references.

## Test and Build Signals

Expected build outputs are `tulip.o` when `CONFIG_TULIP` is enabled, `de2104x.o` for `CONFIG_DE2104X`, and `dmfe.o` for `CONFIG_DM9102`. Link success of `tulip.o` confirms that `21142.c`, `eeprom.c`, and `interrupt.c` are wired with the rest of the Tulip core.
