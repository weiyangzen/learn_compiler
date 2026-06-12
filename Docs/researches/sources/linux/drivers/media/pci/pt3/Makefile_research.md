# Research: sources/linux/drivers/media/pci/pt3/Makefile

## Purpose
This Makefile builds the Earthsoft PT3 module from its board, I2C, and DMA source files.

## Important APIs/Data Structures
- `earth-pt3-objs += pt3.o pt3_i2c.o pt3_dma.o` defines the module object list.
- `obj-$(CONFIG_DVB_PT3) += earth-pt3.o` binds the module to Kconfig.
- `ccflags-y` adds DVB frontend and tuner include paths.

## Control Flow
There is no runtime flow. Kbuild compiles and links the three PT3 implementation files into one module when `CONFIG_DVB_PT3` is enabled.

## Dependencies
The include paths support `tc90522.h`, `mxl301rf.h`, and `qm1d1c0042.h` included through `pt3.h` and used by `pt3.c`.

## Integration Points
The object split matches the listed source responsibilities: PCI/frontend lifecycle in `pt3.c`, DMA descriptors and polling support in `pt3_dma.c`, and the custom I2C command engine in `pt3_i2c.c`.

## Risks
Removing any object breaks symbols declared in `pt3.h`. Adding a new PT3 helper source requires extending `earth-pt3-objs` or the module will fail to link.

## Test/Build Signals
Successful build produces `earth-pt3` from three object files. Link errors for `pt3_alloc_dmabuf`, `pt3_i2c_master_xfer`, or ROM init helpers identify object-list drift.
