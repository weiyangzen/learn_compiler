# Research: sources/linux/drivers/media/pci/intel/ipu6/Makefile

## Purpose
This Makefile declares the IPU6 object composition for the Linux media PCI build. It splits IPU6 into a core module (`intel-ipu6`) and an input-system module (`intel-ipu6-isys`) controlled by `CONFIG_VIDEO_INTEL_IPU6`.

## Important APIs/data structures
The important build variables are `intel-ipu6-y`, `intel-ipu6-isys-y`, and two `obj-$(CONFIG_VIDEO_INTEL_IPU6)` lines. The core object includes `ipu6.o`, `ipu6-bus.o`, `ipu6-dma.o`, `ipu6-mmu.o`, `ipu6-buttress.o`, `ipu6-cpd.o`, and `ipu6-fw-com.o`. The ISYS object includes `ipu6-isys.o`, CSI2, firmware ISYS, video, queue, subdev, and three PHY implementations.

## Control flow
There is no runtime control flow. Kbuild aggregates the listed object files into the two module objects whenever the Kconfig symbol is enabled.

## Dependencies
This file depends on Kbuild conventions and the Kconfig symbol defined in the same directory. It encodes compile/link dependencies among the source files: common bus/DMA/firmware services are in the core object, while sensor capture and PHY-specific code are in the ISYS object.

## Integration points
The Makefile is the local integration point that ensures exported symbols from the core module are available to ISYS code via the `INTEL_IPU6` namespace. It also determines which PHY implementations are always built with the ISYS module.

## Risks
If a source file is omitted from the relevant object list, runtime paths may fail to link or platform variants may lose PHY support. If a file is placed in the wrong module, namespace exports and module load order can break.

## Test/build signals
The primary signal is successful kernel module build with `CONFIG_VIDEO_INTEL_IPU6`. Link-time checks should cover symbol placement between core and ISYS objects.
