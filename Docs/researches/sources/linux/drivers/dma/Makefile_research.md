# Research: sources/linux/drivers/dma/Makefile

## Purpose
This `Makefile` is the build dispatcher for the DMA subsystem. It maps `CONFIG_*` selections onto the DMA core objects, individual controller drivers, and controller subdirectories.

## Important APIs/Data Structures
- Debug flag propagation:
  - `subdir-ccflags-$(CONFIG_DMADEVICES_DEBUG) := -DDEBUG`
  - `subdir-ccflags-$(CONFIG_DMADEVICES_VDEBUG) += -DVERBOSE_DEBUG`
- Core objects:
  - `dmaengine.o`
  - `virt-dma.o`
  - `acpi-dma.o`
  - `of-dma.o`
- Relevant targets in this work item:
  - `altera-msgdma.o`
  - `amba-pl08x.o`
  - `amd/`

## Control Flow
- Kbuild evaluates each `obj-$(CONFIG_...)` line and includes the object or directory when the symbol is enabled.
- `obj-y += amd/` means the AMD subdirectory is always descended into, while contents inside that subdirectory still depend on its own config symbols.
- Some drivers use composite object lists such as `fsl-edma-objs`, but the files in this work item mostly use direct object or subdirectory inclusion.

## Dependencies
- Relies on `drivers/dma/Kconfig` to define the symbols.
- Uses standard Kbuild object list semantics.

## Integration Points
- `drivers/dma/amd/Makefile` continues the build graph for AMD DMA drivers.
- Debug options here influence compile-time behavior of all files under `drivers/dma/`.

## Risks
- Because `obj-y += amd/` is unconditional, the AMD subdirectory must remain build-clean even when no AMD driver is selected.
- Subdir-wide debug flags can alter logging and possibly timing-sensitive behavior across many DMA drivers.

## Test/Build Signals
- Build outcomes are directly visible from whether the expected objects appear in Kbuild output.
- Enabling `CONFIG_DMADEVICES_DEBUG` or `CONFIG_DMADEVICES_VDEBUG` changes compiler flags for the whole subtree.
