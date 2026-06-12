# Research: sources/linux/drivers/mtd/devices/Makefile

## Purpose
This Makefile maps self-contained MTD device Kconfig symbols to object files. It is the build integration point for the drivers configured in `drivers/mtd/devices/Kconfig`.

## Important APIs and Data Structures
- Object mappings include `docg3.o`, `block2mtd.o`, `bcm47xxsflash.o`, `mchp23k256.o`, and `mchp48l640.o` for files in this work item.
- It also builds other MTD devices such as `slram.o`, `phram.o`, `mtdram.o`, `mtd_dataflash.o`, and platform-specific flash drivers.
- `CFLAGS_docg3.o += -I$(src)` ensures generated trace include lookup for `docg3.h`.

## Control Flow
Kbuild evaluates each `obj-$(CONFIG_...)` assignment. If a symbol is built-in, the object is linked into the kernel; if modular, the object is built as a module; if disabled, it is omitted.

## Dependencies
This file depends on Kconfig symbols from the adjacent `Kconfig` and on the source files named in each object assignment. The special DOCG3 CFLAGS depends on Kbuild passing `$(src)` so the trace header include path resolves.

## Integration Points
Driver source files depend on this Makefile for compilation and module creation. Kconfig selects the symbols, this Makefile creates the build graph, and module macros inside each source file provide runtime registration.

## Risks
Missing or mismatched object names make a Kconfig option ineffective. Style differences in whitespace are low risk but can obscure review. Removing the DOCG3 include flag may break trace-event compilation.

## Test and Build Signals
Build signals are object generation for each selected symbol. For this work item, useful targets include enabling `CONFIG_MTD_BLOCK2MTD`, `CONFIG_MTD_DOCG3`, `CONFIG_MTD_BCM47XXSFLASH`, `CONFIG_MTD_MCHP23K256`, and `CONFIG_MTD_MCHP48L640` and confirming the expected modules or built-ins are produced.
