# Research: sources/linux/drivers/usb/chipidea/ci_hdrc_pci.c

## Purpose
`ci_hdrc_pci.c` is the PCI glue driver for ChipIdea/CI13xxx controllers. It turns selected PCI devices into `ci_hdrc` platform children and registers a generic NOP USB PHY for the core.

## Important APIs/Data Structures
`struct ci_hdrc_pci` stores the child ChipIdea platform device and NOP PHY platform device. Static platform data variants set driver name, capability offset, and Penwell power budget. The PCI driver callbacks are `ci_hdrc_pci_probe` and `ci_hdrc_pci_remove`.

## Control Flow
Probe reads platform data from the PCI ID table, enables the PCI device with managed PCI APIs, verifies IRQ, enables bus mastering and MWI, registers a generic NOP PHY, builds memory and IRQ resources from BAR0 and `pdev->irq`, and calls `ci_hdrc_add_device`. Remove unregisters the child core and NOP PHY.

## Dependencies
Dependencies include PCI, platform device APIs, interrupts, USB gadget/ChipIdea platform data, and `usb_phy_generic_register`. The PCI ID table provides the glue policy for MIPS and Intel devices.

## Integration Points
The generated `ci_hdrc` platform device consumes resources originating from the PCI function. The note about EHCI PCI bypass indicates integration with the generic EHCI PCI driver: matching IDs may need to be excluded there so this driver can bind first.

## Risks
The NOP PHY is manually unregistered if child creation fails and during remove; incorrect ordering could leak or remove it too early. PCI IDs must carry valid platform data or probe fails. BAR/IRQ assumptions are fixed to BAR0 plus one IRQ resource.

## Test/Build Signals
Build requires PCI and NOP USB transceiver support. Runtime signals include successful PCI binding, child `ci_hdrc` probe, NOP PHY registration, and no conflict with `ehci-pci` for listed devices.
