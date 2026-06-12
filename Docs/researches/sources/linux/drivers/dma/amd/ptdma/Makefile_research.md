# Research: sources/linux/drivers/dma/amd/ptdma/Makefile

## Purpose
This file defines how the PTDMA driver is linked. It groups core logic, dmaengine glue, debugfs support, and the optional PCI transport into one composite object.

## Important APIs/Data Structures
- Final object: `ptdma.o`
- Mandatory pieces:
  - `ptdma-dev.o`
  - `ptdma-dmaengine.o`
  - `ptdma-debugfs.o`
- Conditional PCI piece:
  - `ptdma-pci.o` when `CONFIG_PCI` is enabled

## Control Flow
- Enabling `CONFIG_AMD_PTDMA` causes `ptdma.o` to be built.
- The composite object always contains the core engine, DMAengine adaptation, and debugfs reporting.
- PCI enumeration is linked in conditionally.

## Dependencies
- `CONFIG_AMD_PTDMA`
- Standard Kbuild composite object semantics

## Integration Points
- The object split matches the code split:
  - core queue execution,
  - generic DMAengine exposure,
  - debug visibility,
  - PCI discovery.

## Risks
- As with AE4DMA, conditional PCI linkage means non-PCI compile-test coverage depends on transport-independent core code remaining clean.

## Test/Build Signals
- Build output should show a single `ptdma.o` linked from the listed component objects.
