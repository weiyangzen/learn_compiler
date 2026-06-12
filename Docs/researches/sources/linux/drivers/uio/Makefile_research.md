# Research: sources/linux/drivers/uio/Makefile

## Purpose
This Makefile maps UIO Kconfig symbols to the object files built for the Userspace I/O subsystem.

## Important APIs and Data Structures
There are no C APIs or data structures. The important entries are `obj-$(CONFIG_UIO) += uio.o` for the core and per-driver object selections for CIF, generic platform IRQ, dynamic-memory generic IRQ, AEC, SERCOS3, generic PCI, NETX, MF624, Freescale eLBC/GPCM, Hyper-V generic, DFL, and PCI generic SVA.

## Control Flow
Kbuild evaluates each `obj-$(CONFIG_...)` assignment. Built-in `y` symbols link objects into the kernel image; module `m` symbols build loadable modules; unset symbols omit the object.

## Dependencies
This file depends on Kbuild and the symbols declared in `drivers/uio/Kconfig`. The object names must match corresponding source files in the same directory.

## Integration Points
It is the build bridge between UIO configuration and source compilation. The core `uio.o` must be available for leaf drivers that call `uio_register_device()` or `devm_uio_register_device()`.

## Risks
An object listed without matching Kconfig dependencies can fail compilation on architectures lacking required subsystems. A missing Makefile entry means a visible Kconfig option will not produce a driver. The file also references UIO source files outside this work item, so changes here can affect more than the listed subset.

## Test and Build Signals
Build signals include expected object/module creation when toggling each UIO config. A minimal signal for this subset is that enabling `CONFIG_UIO`, `CONFIG_UIO_DMEM_GENIRQ`, `CONFIG_UIO_AEC`, `CONFIG_UIO_CIF`, `CONFIG_UIO_DFL`, `CONFIG_UIO_FSL_ELBC_GPCM`, `CONFIG_UIO_HV_GENERIC`, and `CONFIG_UIO_MF624` selects the matching objects.
