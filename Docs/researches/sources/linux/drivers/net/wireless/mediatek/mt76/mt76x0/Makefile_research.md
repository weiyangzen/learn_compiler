# Research: sources/linux/drivers/net/wireless/mediatek/mt76/mt76x0/Makefile

## Purpose
This Makefile maps mt76x0 Kconfig symbols to kernel objects and groups common and bus-specific source files into modules.

## Important APIs/data structures
The object targets are `mt76x0-common.o`, `mt76x0u.o`, and `mt76x0e.o`. `mt76x0-common-y` includes `init.o`, `main.o`, `eeprom.o`, and `phy.o`. `mt76x0u-y` includes `usb.o` and `usb_mcu.o`; those files are outside this work item. `mt76x0e-y` includes `pci.o` and `pci_mcu.o`.

## Control flow
The build system includes objects according to `obj-$(CONFIG_MT76x0U)`, `obj-$(CONFIG_MT76x0E)`, and `obj-$(CONFIG_MT76x0_COMMON)`. If either bus variant selects common support, the shared object is built alongside the bus-specific object.

## Dependencies
This file depends on Kbuild variable semantics and the symbols from `Kconfig`. It assumes the common files provide exported symbols used by both USB and PCIe implementations, while each bus object supplies probe/MCU transport specifics.

## Integration points
The Makefile ties the listed source files into the kernel build. For this subset, `init.c`, `main.c`, `eeprom.c`, and `phy.c` become common functionality, while `pci.c` and `pci_mcu.c` become the PCIe module. Header-only files such as `mt76x0.h`, `eeprom.h`, `mcu.h`, and `phy.h` are consumed through includes.

## Risks
Adding common code that depends on bus-specific symbols can cause link failures when only one bus is enabled. Moving files between common and bus-specific objects can change module boundaries and exported-symbol requirements. The commented `ccflags-y := -DDEBUG` should remain disabled unless debug builds are intended.

## Test/build signals
Build signals include successful `CONFIG_MT76x0_COMMON`, `CONFIG_MT76x0U`, and `CONFIG_MT76x0E` module links. Linker errors for missing `EXPORT_SYMBOL_GPL` or duplicate definitions would indicate object grouping problems.
