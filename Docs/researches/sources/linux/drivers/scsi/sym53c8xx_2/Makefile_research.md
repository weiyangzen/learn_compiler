# Research: sources/linux/drivers/scsi/sym53c8xx_2/Makefile

## Purpose
This Makefile defines the build composition for the second-generation Symbios/LSI/NCR 53C8XX PCI SCSI driver. It declares which object files are linked into the `sym53c8xx` composite object and ties the final object to the `CONFIG_SCSI_SYM53C8XX_2` Kconfig symbol.

## Important APIs/Data Structures
There are no C APIs or data structures in this file. Its important build variables are `sym53c8xx-objs`, listing `sym_fw.o`, `sym_glue.o`, `sym_hipd.o`, `sym_malloc.o`, and `sym_nvram.o`, and `obj-$(CONFIG_SCSI_SYM53C8XX_2)`, which emits `sym53c8xx.o` when the config symbol is enabled.

## Control Flow
Kbuild reads the object list, compiles each listed translation unit, links them into the composite `sym53c8xx.o`, and includes that object in the kernel or module build depending on the configuration value. `sym_fw.o` is the firmware/script support object represented by the listed `sym_fw.c`.

## Dependencies
The Makefile depends on Kbuild composite-object conventions and on the listed source files existing in the same directory. It also depends on the Kconfig symbol `CONFIG_SCSI_SYM53C8XX_2` being defined elsewhere in the SCSI build system.

## Integration Points
This file is the build integration point for the Symbios driver directory. It connects firmware code, glue code, host-interface logic, memory helpers, and NVRAM support into one driver artifact.

## Risks
Removing or reordering objects can create unresolved symbols or change initialization/link behavior. Adding a source file without updating `sym53c8xx-objs` leaves it unbuilt. Because this is a composite object, duplicate global symbols among component objects would fail at link time.

## Test/Build Signals
The relevant signal is a successful kernel/module build with `CONFIG_SCSI_SYM53C8XX_2=y` or `m`. Build logs should show all five component objects compiled and linked into `sym53c8xx.o`. Disabling the config symbol should omit the composite driver from the build.
