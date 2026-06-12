# Research: sources/linux/drivers/media/pci/intel/ipu6/Kconfig

## Purpose
This Kconfig entry exposes the Intel IPU6 media driver as `CONFIG_VIDEO_INTEL_IPU6`. It describes the driver as the sixth-generation Intel Image Processing Unit capture stack and controls whether the core and ISYS modules are built.

## Important APIs/data structures
The key symbol is `VIDEO_INTEL_IPU6`, a tristate. It depends on ACPI or compile testing, V4L2 video support, x86 with DMA, and an IPU bridge dependency expression. It selects `AUXILIARY_BUS`, `IOMMU_IOVA`, `VIDEO_V4L2_SUBDEV_API`, `MEDIA_CONTROLLER`, `VIDEOBUF2_DMA_SG`, and `V4L2_FWNODE`.

## Control flow
Kconfig has no runtime flow. During configuration, enabling this symbol pulls in the prerequisite framework symbols that the IPU6 source files use. The Makefile then uses this symbol to build `intel-ipu6.o` and `intel-ipu6-isys.o`.

## Dependencies
The entry ties the driver to ACPI-described camera platforms or compile-test builds, V4L2/media-controller infrastructure, x86 DMA-capable systems, auxiliary devices, IOVA allocation, fwnode parsing, and vb2 DMA-SG buffers.

## Integration points
This is the build-system integration point for every IPU6 file in this group. It must stay aligned with source usage in the bus, DMA, buttress, CPD, firmware communication, ISYS, CSI2, and PHY code.

## Risks
Missing selects can produce unresolved symbols or disabled APIs when the driver is enabled. Overly broad dependencies can allow builds on platforms where the hardware or DMA/IOMMU assumptions are invalid; overly narrow dependencies reduce compile-test coverage.

## Test/build signals
The expected build signal is that `CONFIG_VIDEO_INTEL_IPU6=m` or `y` causes both IPU6 modules listed in the Makefile to compile. `COMPILE_TEST` coverage is explicitly supported through the `ACPI || COMPILE_TEST` dependency.
