# Research: sources/linux/drivers/mtd/parsers/Makefile

## Purpose

This Makefile maps MTD partition parser Kconfig symbols to parser object files. It is the build-time registry for the parser implementations in this directory.

## Important APIs/Data Structures

- `obj-$(CONFIG_MTD_OF_PARTS) += ofpart.o` builds the composite OF parser object.
- `ofpart-y` adds `ofpart_core.o`, while sub-options add `ofpart_bcm4908.o` and `ofpart_linksys_ns.o`.
- Parser mappings include `cmdlinepart.o`, `afs.o`, `parser_trx.o`, `redboot.o`, `qcomsmempart.o`, `scpart.o`, and others.

## Control Flow

Kbuild evaluates each `obj-$(CONFIG_...)` assignment and compiles parser objects for enabled symbols. For OF partition parsing, it links multiple implementation objects into the `ofpart.o` composite depending on sub-options.

## Dependencies

The Makefile depends on Kconfig symbols from `Kconfig` and on each referenced parser source providing its own module/parser registration. Composite `ofpart` entries depend on the corresponding `ofpart-*.c` files and headers.

## Integration Points

This file connects Kconfig selections to parser code. For the listed work item, `CONFIG_MTD_AFS_PARTS` maps directly to `afs.o`, and parser availability later affects MTD partition discovery during device registration.

## Risks

Mismatch between Kconfig symbols and object names causes parsers to silently disappear from builds or fail at link time. Composite OF parser ordering matters because all selected pieces are linked into one object. A parser compiled but not registered in its source still contributes no runtime functionality.

## Test/Build Signals

Build signals are generated object files matching enabled symbols and successful linkage of composite objects such as `ofpart.o`. For AFS, enabling `CONFIG_MTD_AFS_PARTS` should compile `afs.o`.
