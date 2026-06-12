# Research: sources/linux/drivers/scsi/aacraid/Makefile

## Purpose
Defines how the Adaptec AACRAID SCSI driver is built as a composite kernel object when `CONFIG_SCSI_AACRAID` is enabled.

## Important APIs/Data Structures
The build targets are `obj-$(CONFIG_SCSI_AACRAID) := aacraid.o` and `aacraid-objs := linit.o aachba.o commctrl.o comminit.o commsup.o dpcsup.o rx.o sa.o rkt.o nark.o src.o`. There are no C APIs or runtime data structures in this file; its data is the object composition list consumed by Kbuild.

## Control Flow
Kbuild includes `aacraid.o` only when the AACRAID config symbol is enabled. The composite object is linked from initialization, HBA, communication, deferred processing, and controller-family source objects listed in `aacraid-objs`.

## Dependencies
Depends on the kernel Kbuild system and the `CONFIG_SCSI_AACRAID` Kconfig symbol. The object list depends on matching `.c` files in the same driver directory, though this report only covers the listed Makefile.

## Integration Points
This Makefile connects the AACRAID driver directory to the broader SCSI driver build. The resulting `aacraid.o` is what the parent SCSI Makefile or module build uses for built-in or modular AACRAID support.

## Risks
Omitting an object from `aacraid-objs` can produce unresolved symbols or missing controller support. Adding an object without a matching source file or with incorrect ordering can break the driver build. The file has no local validation of which controller-family objects are required for each hardware variant.

## Test/Build Signals
Enable `CONFIG_SCSI_AACRAID` and build the SCSI driver tree or module. Useful signals are successful compilation of every listed object, successful final link of `aacraid.o`, no unresolved symbols from the composite object, and module/built-in packaging controlled by the config symbol.
