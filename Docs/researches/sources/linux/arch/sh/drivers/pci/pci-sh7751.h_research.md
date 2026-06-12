# Research: sources/linux/arch/sh/drivers/pci/pci-sh7751.h

## Purpose
Header for the SH PCI host-controller family in `sources/linux/arch/sh/drivers/pci/pci-sh7751.h`. It collects register definitions, helper macros, and data layouts shared by the matching controller driver.

## Important APIs/Data Structures
- Key macros or constants: `_PCI_SH7751_H_`, `SH7751_VENDOR_ID`, `SH7751_DEVICE_ID`, `SH7751R_DEVICE_ID`, `SH7751_PCI_CONFIG_BASE`, `SH7751_PCI_CONFIG_SIZE`, `SH7751_PCI_MEMORY_BASE`, `SH7751_PCI_MEM_SIZE`, ....

## Control Flow
`pci-sh7751.h` is mostly declarative. Control flow is supplied by whichever SH boot, build, or subsystem code includes the declarations and then executes the resulting callbacks or macros.

## Dependencies
- Observed subsystem dependencies: `PCI core structures`.

## Integration Points
- Forms part of the SH PCI stack: host-controller drivers, access ops, generic scan logic, and board fixups must match each other's expectations.

## Risks
- PCI controller mistakes can mis-size resources, corrupt config-space access, or route interrupts incorrectly across all downstream devices.

## Test/Build Signals
- Validation is mostly indirect through successful build integration and the absence of bring-up regressions on the targeted SH board or controller.
