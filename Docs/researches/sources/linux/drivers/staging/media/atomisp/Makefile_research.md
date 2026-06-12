# Research: sources/linux/drivers/staging/media/atomisp/Makefile

## Purpose
This Makefile builds the AtomISP staging driver, its I2C sensor subdirectory, and a large set of ISP/CSS support objects with the required include paths and defines.

## Important APIs/Data Structures
`obj-$(CONFIG_INTEL_ATOMISP) += i2c/` descends into sensor drivers. `obj-$(CONFIG_VIDEO_ATOMISP)` builds `atomisp.o` and `pci/atomisp_gmin_platform.o`. `atomisp-objs` lists the many PCI, CSS, ISP kernel, runtime, MMU, HMM, and support objects. `INCLUDES`, `DEFINES`, and `ccflags-y` configure the compilation environment.

## Control Flow
kbuild enters the I2C directory for `INTEL_ATOMISP`, builds the main aggregate object for `VIDEO_ATOMISP`, then applies include paths and host/CSS defines to compile the large object list.

## Dependencies
The file depends on the AtomISP source tree layout, many generated or imported CSS headers, and configuration symbols from AtomISP Kconfig.

## Integration Points
It integrates the AtomISP PCI/media driver with the sensor I2C subtree and Intel gmin platform support.

## Risks
The object and include lists are long and manually maintained, increasing risk of stale paths, duplicate entries, or missing include directories. Staging debug is forced with `-DDEBUG`, which may affect log volume and behavior.

## Test/Build Signals
Signals include successful compilation of `atomisp.o`, `pci/atomisp_gmin_platform.o`, and traversal into `i2c/` when enabled. Include-path failures will surface quickly as missing CSS or AtomISP headers.
