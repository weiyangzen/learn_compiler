# Research: sources/linux/drivers/media/i2c/adv748x/Makefile

## Purpose
This Makefile builds the ADV748x driver as a single composite object from four implementation files: AFE, core, CSI-2, and HDMI. It connects the split driver to the kernel media build through `CONFIG_VIDEO_ADV748X`.

## Important APIs/data structures
The key build variable is `adv748x-objs`, listing `adv748x-afe.o`, `adv748x-core.o`, `adv748x-csi2.o`, and `adv748x-hdmi.o`. `obj-$(CONFIG_VIDEO_ADV748X) += adv748x.o` tells kbuild to link those objects into `adv748x.o` when the config symbol is enabled.

## Control flow
There is no runtime control flow. Build flow is kbuild-driven: each listed source is compiled, then linked into the combined `adv748x` module or built-in object depending on kernel configuration.

## Dependencies
The Makefile depends on the parent kbuild context defining `CONFIG_VIDEO_ADV748X`. The object list assumes all four ADV748x source files and their shared header are present and mutually compatible.

## Integration points
This file integrates the ADV748x driver directory with the Linux media I2C driver build. It ensures symbols defined across the split files, such as `adv748x_hdmi_init()`, `adv748x_afe_init()`, and `adv748x_csi2_init()`, are linked together.

## Risks
Omitting a split object would produce link failures or missing functionality. Adding a new source file without updating `adv748x-objs` would leave its symbols out of the final driver. Ordering is not generally meaningful for linking here, but the list documents the intended decomposition.

## Test/build signals
The main signal is a successful kernel/module build with `CONFIG_VIDEO_ADV748X=y` or `m`. Link errors in cross-file functions would immediately indicate Makefile/object-list drift.
