# Research: sources/linux/include/media/ipu6-pci-table.h

## Purpose
Defines Intel IPU6-family PCI device IDs and a reusable pci_device_id table.

## Important APIs/Data Structures
- PCI_DEVICE_ID_INTEL_IPU6, IPU6SE, IPU6EP_ADLP, IPU6EP_ADLN, IPU6EP_RPLP, and IPU6EP_MTL constants.
- static const struct pci_device_id ipu6_pci_tbl[] lists Intel vendor matches and a terminating empty entry.

## Control Flow
PCI drivers include the table for module/device matching; the PCI core uses it during probe binding.

## Dependencies
- linux/pci.h for struct pci_device_id and PCI_VDEVICE.

## Integration Points
- Shared by IPU6 PCI drivers to keep ID coverage centralized.

## Risks
- The table is static const in a header, so each including translation unit gets its own copy.
- Missing newer device IDs prevents probe on supported hardware.

## Test/Build Signals
Compile including drivers and verify modalias/device matching for each listed PCI ID.
