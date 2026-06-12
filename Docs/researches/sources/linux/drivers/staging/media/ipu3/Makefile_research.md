# Research: sources/linux/drivers/staging/media/ipu3/Makefile

## Purpose

`ipu3/Makefile` defines the object composition for the Intel IPU3 ImgU staging driver and connects the build target to `CONFIG_VIDEO_IPU3_IMGU`.

## Important APIs and Data Structures

The Makefile appends component objects to `ipu3-imgu-objs`: `ipu3-mmu.o`, `ipu3-dmamap.o`, `ipu3-tables.o`, `ipu3-css-pool.o`, `ipu3-css-fw.o`, `ipu3-css-params.o`, `ipu3-css.o`, `ipu3-v4l2.o`, and `ipu3.o`. It then maps `obj-$(CONFIG_VIDEO_IPU3_IMGU)` to `ipu3-imgu.o`.

## Control Flow

Kernel build logic expands `obj-$(CONFIG_VIDEO_IPU3_IMGU)`. If the config is `m`, the listed objects are linked into the `ipu3-imgu.ko` module. If the config is `y`, they are linked into the built-in kernel object for this directory. If unset, none of the IPU3 ImgU objects are built.

## Dependencies

The Makefile depends on the Kconfig symbol defined in `ipu3/Kconfig` and on all listed source/object files existing in the same directory. The object list implies dependencies on MMU/IOMMU mapping code, CSS firmware handling, parameter tables, V4L2 glue, and the main IPU3 driver entry point.

## Integration Points

This file integrates the IPU3 ImgU driver with the kernel's recursive build system. The parent staging media Makefile must descend into this directory for the mapping to matter, and Kconfig must expose `CONFIG_VIDEO_IPU3_IMGU` to users or defconfigs.

## Risks

Adding, removing, or renaming source files requires keeping `ipu3-imgu-objs` synchronized. Object order can matter for initcall references or linker diagnostics, so changes should be deliberate. If Kconfig dependencies are too broad or too narrow, the Makefile may attempt to build objects without required subsystem support or hide a valid build.

## Test and Build Signals

Build signals are direct: `CONFIG_VIDEO_IPU3_IMGU=m` should link every listed object into `ipu3-imgu.ko`, and `CONFIG_VIDEO_IPU3_IMGU=y` should link the composite object built-in. A clean `make M=drivers/staging/media/ipu3` or equivalent subtree build should catch missing objects and unresolved symbols.
