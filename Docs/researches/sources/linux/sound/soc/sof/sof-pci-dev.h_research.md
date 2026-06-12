# Research: sources/linux/sound/soc/sof/sof-pci-dev.h

## Purpose
This header declares the generic PCI SOF wrapper interface used by PCI-specific SOF platform drivers.

## Important APIs/Data Structures
It declares `sof_pci_pm`, `sof_pci_probe`, `sof_pci_remove`, and `sof_pci_shutdown`. The functions operate on `struct pci_dev` and PCI ID table entries carrying SOF descriptor data.

## Control Flow
There is no runtime logic in the header. Per-platform PCI drivers include it and wire the declared functions into their `struct pci_driver`.

## Dependencies
It depends on PCI device types and Linux device PM operations.

## Integration Points
This header is the exported contract for common PCI probe/remove/shutdown and PM behavior implemented by `sof-pci-dev.c`.

## Risks
Platform drivers must ensure their PCI IDs carry a valid `struct sof_dev_desc`; otherwise common probe cannot initialize SOF.

## Test/Build Signals
Compilation confirms the common PCI wrapper is available. Runtime validation comes from PCI SOF driver binding, core probe, suspend/resume, and shutdown paths.
