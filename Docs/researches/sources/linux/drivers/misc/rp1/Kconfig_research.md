# Research: sources/linux/drivers/misc/rp1/Kconfig

## Purpose
Defines the Kconfig option for the Raspberry Pi RP1 PCIe peripheral controller misc driver.

## Important APIs/Data Structures
The symbol is `MISC_RP1`, a tristate option depending on `OF_IRQ` and `PCI_MSI`.

## Control Flow
When enabled, Kbuild can compile the RP1 PCI driver. The dependency requires device-tree IRQ support and PCI MSI support because the driver creates an IRQ domain over MSI-X vectors and populates child DT devices.

## Dependencies
Depends on Kconfig, Open Firmware IRQ support, and PCI MSI support.

## Integration Points
The matching Makefile builds `rp1_pci.o` when `MISC_RP1` is selected.

## Risks
Systems without OF IRQ or PCI MSI cannot use this driver. Enabling it on non-RP1 platforms is harmless unless matching PCI IDs are present.

## Test/Build Signals
Build matrix should verify the option appears only when dependencies are met and produces `rp1_pci.o` when selected.
