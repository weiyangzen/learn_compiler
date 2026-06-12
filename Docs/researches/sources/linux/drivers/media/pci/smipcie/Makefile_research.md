# Research: sources/linux/drivers/media/pci/smipcie/Makefile

## Purpose
This Makefile defines how the SMI PCIe driver object is built and adds include paths for tuner and DVB frontend headers.

## Important APIs/data structures
- `smipcie-objs := smipcie-main.o smipcie-ir.o` links the main PCI/DVB/DMA implementation with the IR implementation.
- `obj-$(CONFIG_DVB_SMIPCIE) += smipcie.o` ties object construction to Kconfig.
- `ccflags-y` adds `drivers/media/tuners` and `drivers/media/dvb-frontends` include directories.

## Control flow
There is no runtime flow. Kernel kbuild uses this file to compile the two source files into one module or built-in object when `CONFIG_DVB_SMIPCIE` is enabled.

## Dependencies
The Makefile depends on the Kconfig symbol `CONFIG_DVB_SMIPCIE`. The include paths are needed by `smipcie-main.c` for headers such as `m88ds3103.h`, `ts2020.h`, `m88rs6000t.h`, `si2168.h`, and `si2157.h`.

## Integration points
The resulting `smipcie.o` contains both DVB PCI functionality and remote-control support. This matches `smipcie.h`, which declares IR functions used by `smipcie-main.c`.

## Risks
Adding a new source file requires updating `smipcie-objs`; otherwise code may compile in isolation but not link into the module. Header path reliance means moving frontend/tuner headers in the tree requires Makefile maintenance.

## Test/build signals
Expected build signal is generation of `smipcie.o` from both listed objects. Link errors for `smi_ir_*` indicate `smipcie-ir.o` is missing. Include errors for tuner/frontend headers indicate `ccflags-y` or media tree layout problems.
