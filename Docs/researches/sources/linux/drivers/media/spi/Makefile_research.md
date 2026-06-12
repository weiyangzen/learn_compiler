# Research: sources/linux/drivers/media/spi/Makefile

## Purpose
This Makefile maps Media SPI Kconfig symbols to object files and adds an include path needed by the CXD2880 SPI adapter.

## Important APIs/data structures
The file sets `ccflags-y += -I $(srctree)/drivers/media/dvb-frontends/cxd2880`, making the CXD2880 frontend headers visible to C files in this directory. Object rules are `obj-$(CONFIG_CXD2880_SPI_DRV) += cxd2880-spi.o` and `obj-$(CONFIG_VIDEO_GS1662) += gs1662.o`.

## Control flow
Kbuild evaluates the `obj-*` variables according to the final kernel configuration. If `CONFIG_CXD2880_SPI_DRV` is built-in or module, `cxd2880-spi.o` is built accordingly. The same applies to `CONFIG_VIDEO_GS1662` and `gs1662.o`.

## Dependencies
The Makefile depends on Kbuild, the Kconfig symbols from the companion Kconfig file, and the CXD2880 DVB frontend header directory. It assumes source names match object names in this directory.

## Integration points
This is the build integration point between `Kconfig` and source files. It links `cxd2880-spi.c` with the media SPI directory build and ensures `#include "cxd2880.h"` can resolve via the added include path.

## Risks
The comment asks that entries remain sorted by Kconfig name; future additions can drift. The include path is directory-wide, so it affects all objects in this folder, not just CXD2880. If the frontend header path changes, CXD2880 SPI builds fail.

## Test/build signals
Run Kbuild with `CONFIG_CXD2880_SPI_DRV=m` or `y` and verify `cxd2880-spi.o` compilation. Also verify `CONFIG_VIDEO_GS1662` selects `gs1662.o` and that the directory remains sorted when adding new SPI media drivers.
