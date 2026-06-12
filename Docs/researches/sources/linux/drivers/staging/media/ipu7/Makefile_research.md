# Research: sources/linux/drivers/staging/media/ipu7/Makefile

## Purpose
This Makefile defines how the IPU7 staging media driver is split into build objects and modules.

## Important APIs/Data Structures
- `intel-ipu7-objs` builds the core module from PCI/device, auxiliary bus, DMA, MMU, buttress, CPD, syscom, and boot code.
- `intel-ipu7-isys-objs` builds the imaging-system module from ISYS core, CSI-2, CSI PHY, firmware ISYS messaging, video, queue, and subdevice code.
- Both modules are gated by `obj-$(CONFIG_VIDEO_INTEL_IPU7)`.

## Control Flow
The file has build-time control flow only: enabling the Kconfig symbol causes Kbuild to compile and link the listed object groups.

## Dependencies
It depends on source files in the same directory and on `CONFIG_VIDEO_INTEL_IPU7` from Kconfig. The object split implies exported symbols from the core module are used by the ISYS module.

## Integration Points
Core files such as `ipu7-boot.c`, `ipu7-bus.c`, `ipu7-dma.c`, and `ipu7-buttress.c` export the `INTEL_IPU7` namespace for consumers such as `ipu7-fw-isys.c` and ISYS code.

## Risks
Object ordering and module split matter because ISYS depends on core services. Adding a source file to the wrong object group can create unresolved symbols or circular module dependencies.

## Test/Build Signals
A successful module build should produce `intel-ipu7` and `intel-ipu7-isys` when `CONFIG_VIDEO_INTEL_IPU7` is enabled. Namespace import/export warnings are useful signals for module boundary mistakes.
