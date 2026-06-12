# Research: sources/linux/drivers/soc/hisilicon/Makefile

## Purpose
This Makefile connects the Kunpeng HCCS driver to Kbuild.

## Important APIs and Data Structures
The only rule is `obj-$(CONFIG_KUNPENG_HCCS) += kunpeng_hccs.o`.

## Control Flow
Kbuild builds `kunpeng_hccs.o` when `CONFIG_KUNPENG_HCCS` is `y` or `m`; otherwise the directory contributes no object.

## Dependencies
It depends on the sibling Kconfig definition and the broader drivers/soc build.

## Integration Points
This is the build integration point for `kunpeng_hccs.c`.

## Risks
There is no separate object split for the large HCCS driver, so any compile error disables the whole feature.

## Test and Build Signals
Build with `CONFIG_KUNPENG_HCCS=m` should produce `kunpeng_hccs.ko`; with `y` it should link built-in.
