# Research: sources/linux/drivers/media/platform/nxp/dw100/Makefile

## Purpose

This Makefile maps the DW100 Kconfig symbol to the dewarper driver object.

## Important APIs/Data Structures

- `obj-$(CONFIG_VIDEO_DW100) += dw100.o` is the only build rule.
- The target object is produced from `dw100.c` and becomes either built-in code or a module depending on the tristate value.

## Control Flow

There is no runtime flow. During Kbuild traversal of the parent NXP media directory, this file conditionally adds `dw100.o` to the build.

## Dependencies

It depends on `CONFIG_VIDEO_DW100` from the sibling `Kconfig` file and on `dw100.c` plus `dw100_regs.h` compiling with the media framework symbols selected there.

## Integration Points

The parent `sources/linux/drivers/media/platform/nxp/Makefile` descends into `dw100/`. This Makefile is the last build link between the Kconfig option and the platform driver registered by `dw100.c`.

## Risks

Because the Makefile contains only one object rule, any split of the driver into multiple C files must update this file. A mismatch between the Kconfig symbol and this rule would make the option ineffective.

## Test/Build Signals

With `CONFIG_VIDEO_DW100=y`, `dw100.o` should be linked into the kernel. With `CONFIG_VIDEO_DW100=m`, Kbuild should produce a `dw100.ko` module containing the platform driver and its module metadata.
