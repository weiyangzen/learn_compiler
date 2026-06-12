# Research: sources/linux/drivers/usb/storage/Makefile

## Purpose
This Makefile maps USB storage Kconfig symbols to compiled objects and modules. It defines the base `usb-storage` object composition, optional debug inclusion, UAS build selection, and individual `ums-*` subdriver module objects.

## Important APIs/Data Structures
`ccflags-y` adds the SCSI include path and defines `DEFAULT_SYMBOL_NAMESPACE` as `"USB_STORAGE"`. `obj-$(CONFIG_USB_UAS)` builds `uas.o`; `obj-$(CONFIG_USB_STORAGE)` builds `usb-storage.o`.

`usb-storage-y` is composed from `scsiglue.o`, `protocol.o`, `transport.o`, `usb.o`, `initializers.o`, `sierra_ms.o`, `option_ms.o`, and `usual-tables.o`. `usb-storage-$(CONFIG_USB_STORAGE_DEBUG)` conditionally adds `debug.o`. Each device-specific module maps to one object list, such as `ums-alauda-y := alauda.o` and `ums-eneub6250-y := ene_ub6250.o`.

## Control Flow
The kernel build system resolves object inclusion from Kconfig symbols. The base module always includes core protocol/transport/glue plus initializers and usual tables, while debug support is conditional. Device-specific `obj-*` entries build separate modules when their matching Kconfig symbols are enabled.

## Dependencies
This file depends on Kbuild semantics, Kconfig symbols from the same directory's Kconfig, and SCSI headers via the include path. The symbol namespace flag aligns exported/imported USB storage symbols across the modules.

## Integration Points
The Makefile is the build integration point for the storage files in this work item: `alauda.c`, `cypress_atacb.c`, `datafab.c`, `ene_ub6250.c`, `freecom.c`, `debug.c`, and `initializers.c`. It also wires other storage subdrivers that are outside this scoped research set.

## Risks
Object name mismatches break module builds even when Kconfig is correct. Because the base `usb-storage` object includes `initializers.o` unconditionally, initializer symbol changes can affect the main module. Conditional debug inclusion means callers of debug APIs must compile cleanly both with and without `CONFIG_USB_STORAGE_DEBUG`.

## Test/Build Signals
High-signal checks are `usb-storage.o` builds with and without debug, and module builds for `ums-alauda`, `ums-cypress`, `ums-datafab`, `ums-eneub6250`, and `ums-freecom`. Namespace import/export diagnostics are also relevant because these subdrivers declare `MODULE_IMPORT_NS("USB_STORAGE")`.
