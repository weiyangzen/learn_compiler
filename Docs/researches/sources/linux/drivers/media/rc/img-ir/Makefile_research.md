# Research: sources/linux/drivers/media/rc/img-ir/Makefile

## Purpose
This Makefile composes the ImgTec IR driver object from core, raw, hardware, and protocol-specific source files according to Kconfig selections.

## Important APIs/Data Structures
`img-ir-y` always includes `img-ir-core.o`. Conditional additions include `img-ir-raw.o`, `img-ir-hw.o`, and protocol files for NEC, JVC, Sony, Sharp, Sanyo, RC5, and RC6. `img-ir-objs := $(img-ir-y)` creates the composite object, and `obj-$(CONFIG_IR_IMG) += img-ir.o` exposes it to the parent build.

## Control Flow
There is no runtime flow. Kbuild expands the conditional object list, links selected pieces into `img-ir.o`, and the parent RC Makefile descends into this directory when `CONFIG_IR_IMG` is enabled.

## Dependencies
It depends on the symbols defined by `img-ir/Kconfig` and on source files in the same directory.

## Integration Points
The core file calls raw and hardware helper functions that are supplied by the conditionally linked objects, so this Makefile is responsible for composing a consistent driver binary.

## Risks
Missing object mappings for newly added protocol symbols would compile without that support even if Kconfig exposes it. The object composition must satisfy references from `img-ir-core.c` for both raw and hardware configurations.

## Test/Build Signals
Build with `CONFIG_IR_IMG=m/y`, raw mode, hardware mode, and each protocol option. Successful signals are a linked `img-ir.o` and no undefined references to raw or hardware helper functions.
