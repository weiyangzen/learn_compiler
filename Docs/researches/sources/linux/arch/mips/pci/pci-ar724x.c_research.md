# Research: sources/linux/arch/mips/pci/pci-ar724x.c

## Purpose
Implements the AR724X PCIe host-controller driver, including link bring-up, single-device config-space access, interrupt setup, and an AR7240 BAR0 hardware workaround.

## Important APIs/Data Structures
`struct ar724x_pci_controller` stores MMIO bases, IRQs, link status, BAR0 workaround state, the embedded `pci_controller`, and resources. Key helpers are `ar724x_pci_check_link`, `ar724x_pci_local_write`, `ar724x_pci_read`, `ar724x_pci_write`, `ar724x_pci_irq_init`, and `ar724x_pci_hw_init`. `ar724x_pci_ops` and `ar724x_pci_irq_chip` connect it to the PCI and IRQ cores.

## Control Flow
Probe maps resources, obtains the parent IRQ and bus resources, optionally runs the full PCIe root-complex initialization sequence if the controller is still in reset, checks link status, initializes child IRQ handling, programs the local COMMAND register, and registers the PCI controller. Config-space access is restricted to `devfn == 0`, matching the single-endpoint topology. Writes to BAR0 on AR7240 cache the intended value and write a magic workaround constant instead so device memory remains accessible.

## Dependencies
Depends on ATH79 reset and PLL helpers, generic platform-driver and IRQ APIs, and PCI core registration.

## Integration Points
This file is the full AR724X host-controller implementation. Device IRQ mapping usually layers on top through ATH79 conventions, while config-space and link control are handled entirely here.

## Risks
The driver assumes a one-device PCIe topology and encodes a non-obvious BAR0 workaround that must remain synchronized with readback behavior. Link-up checks gate almost all access; if hardware timing changes, the init sequence and polling window may become insufficient.

## Test/Build Signals
Important signals are successful link training, stable enumeration of the single endpoint, correct interrupt delivery, and working MMIO despite the AR7240 BAR0 substitution logic.
