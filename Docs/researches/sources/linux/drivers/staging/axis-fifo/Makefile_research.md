# Research: sources/linux/drivers/staging/axis-fifo/Makefile

## Purpose
Builds the AXIS FIFO driver object when `CONFIG_XIL_AXIS_FIFO` is enabled.

## Important APIs/Data Structures
Single kbuild assignment: `obj-$(CONFIG_XIL_AXIS_FIFO) += axis-fifo.o`.

## Control Flow
kbuild compiles `axis-fifo.c` into either built-in code or a module based on the tristate value.

## Dependencies
Depends on the `XIL_AXIS_FIFO` Kconfig symbol.

## Integration Points
Linked from `drivers/staging/Makefile` when the staging subtree includes `axis-fifo/`.

## Risks
Any filename/object mismatch would break the module build; the current mapping is direct.

## Test/Build Signals
A build with `CONFIG_XIL_AXIS_FIFO=m` should produce `axis-fifo.ko`.
