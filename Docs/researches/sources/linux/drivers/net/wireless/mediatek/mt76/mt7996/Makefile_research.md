# Research: sources/linux/drivers/net/wireless/mediatek/mt76/mt7996/Makefile

## Purpose
This Makefile defines the object composition of the MT7996 PCIe driver module/built-in target.

## Important APIs/Data Structures
It builds `mt7996e.o` when `CONFIG_MT7996E` is enabled. Core objects are `pci.o`, `init.o`, `dma.o`, `eeprom.o`, `main.o`, `mcu.o`, `mac.o`, `debugfs.o`, and `mmio.o`. Optional objects are `npu.o` for `CONFIG_MT7996_NPU` and `coredump.o` for `CONFIG_DEV_COREDUMP`.

## Control Flow
There is no runtime control flow. Object inclusion controls which functions are linked and available to the driver.

## Dependencies
It depends on Kconfig symbols and the kernel build system's composite object rules.

## Integration Points
The listed files form the MT7996 driver binary. Conditional inclusion connects NPU and coredump feature code to the rest of the module only when configured.

## Risks
Missing objects cause unresolved symbols; extra conditional objects can expose code paths without required Kconfig dependencies. Object order is conventional but can matter for generated or init sections in broader kernel builds.

## Test/Build Signals
The main signal is successful kernel/module build for `CONFIG_MT7996E=m/y`, with optional successful builds for NPU and coredump configurations.
