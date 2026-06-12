# Research: sources/linux/drivers/scsi/pcmcia/Makefile

## Purpose
This Makefile maps PCMCIA SCSI Kconfig symbols to module objects and composes multi-object modules for the Adaptec AHA152X and Qlogic PCMCIA drivers.

## Important APIs/Data Structures
- `ccflags-y := -I $(srctree)/drivers/scsi` adds the parent SCSI driver include path.
- `obj-$(CONFIG_PCMCIA_*)` lines build `qlogic_cs.o`, `fdomain_cs.o`, `aha152x_cs.o`, `nsp_cs.o`, and `sym53c500_cs.o`.
- `aha152x_cs-objs := aha152x_stub.o aha152x_core.o` combines PCMCIA glue with the included AHA152X core wrapper.
- `qlogic_cs-objs := qlogic_stub.o` names the single-object Qlogic module composition.

## Control Flow
There is no runtime flow. During kbuild, selected Kconfig symbols expand the `obj-*` assignments, compile the corresponding sources, and link module objects.

## Dependencies
This file depends on the kernel kbuild system, the Kconfig symbols from the sibling `Kconfig`, and parent driver headers under `drivers/scsi`.

## Integration Points
The Makefile connects all PCMCIA SCSI source files in this group to the kernel build. `aha152x_core.c` is intentionally a wrapper object included in the AHA152X module rather than a standalone driver. Qlogic, Future Domain, NinjaSCSI, and SYM53C500 each expose a PCMCIA module named by the object line.

## Risks
- The parent include path makes these drivers sensitive to header/name changes in `drivers/scsi`.
- Multi-object naming must match module names described in Kconfig; mismatches would break expected module loading names.
- `aha152x_core.c` includes a C file, so it depends on preprocessor defines being set before inclusion.

## Test/Build Signals
Successful `M=drivers/scsi/pcmcia` or full kernel module builds should produce the selected `*_cs.ko` modules. Build failures would most likely show missing parent SCSI headers or unresolved symbols from the core drivers.
