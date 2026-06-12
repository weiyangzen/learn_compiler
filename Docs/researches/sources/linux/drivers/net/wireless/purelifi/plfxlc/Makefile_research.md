# Research: sources/linux/drivers/net/wireless/purelifi/plfxlc/Makefile

## Purpose
This Makefile defines the PLFXLC driver module object and its component objects.

## Important APIs/Data Structures
The key rules are `obj-$(CONFIG_PLFXLC) := plfxlc.o` and `plfxlc-objs += chip.o firmware.o usb.o mac.o`. These compose one logical driver from chip control, firmware loading, USB transport, and mac80211 integration.

## Control Flow
Kbuild compiles the four component C files and links them into `plfxlc.o` when `CONFIG_PLFXLC` is enabled. If modular, that object becomes `plfxlc.ko`.

## Dependencies
The Makefile depends on the `CONFIG_PLFXLC` Kconfig symbol and on the four listed source files being present. It relies on the kernel build system for include paths and module metadata extracted from `usb.c`.

## Integration Points
It is reached from `purelifi/Makefile`. Its object ordering provides all symbols referenced among PLFXLC files, including USB probe, firmware download helpers, chip operations, and mac80211 allocation/release routines.

## Risks
Any new file-level symbol split must be added here or the module will fail to link. Removing an object can create unresolved references because the code is tightly cross-referenced: `usb.c` calls firmware/chip/mac helpers, `chip.c` calls USB helpers, and `mac.c` calls chip/USB helpers.

## Test/Build Signals
With `CONFIG_PLFXLC=m`, `make M=drivers/net/wireless/purelifi/plfxlc` or a full kernel build should compile all four objects and link `plfxlc.ko` without unresolved symbols.
