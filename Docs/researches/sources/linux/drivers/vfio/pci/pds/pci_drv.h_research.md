# Research: sources/linux/drivers/vfio/pci/pds/pci_drv.h

## Purpose
This header is a minimal include guard and PCI include wrapper for the PDS VFIO PCI driver.

## Important APIs/Data Structures
- It defines `_PCI_DRV_H`.
- It includes `<linux/pci.h>`.
- It declares no driver-specific symbols.

## Control Flow
There is no runtime control flow. The header simply provides a guarded place for PCI-driver shared declarations if the PDS driver grows them later.

## Dependencies
Its only dependency is the Linux PCI core header.

## Integration Points
`pci_drv.c` includes this header alongside the VFIO device and command headers, but the current driver does not rely on any symbols from it beyond the PCI include.

## Risks
The file is currently almost empty. Adding shared declarations here should be justified by more than one translation unit needing them; otherwise local declarations are clearer.

## Test/Build Signals
Compile success confirms the include guard and PCI header are harmless. No independent runtime behavior is associated with this file.
