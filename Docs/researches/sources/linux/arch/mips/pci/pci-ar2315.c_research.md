# Research: sources/linux/arch/mips/pci/pci-ar2315.c

## Purpose
Implements the AR2315/AR2316 PCI host-controller driver, including host self-configuration, config-space access through a remapped memory window, DMA address translation, and interrupt-domain setup.

## Important APIs/Data Structures
`struct ar2315_pci_ctrl` holds MMIO bases, IRQ state, the IRQ domain, and the `pci_controller`. Public hooks include `phys_to_dma`, `dma_to_phys`, `pcibios_map_irq`, `pcibios_plat_dev_init`, and the platform-driver entry points. The config backend is `ar2315_pci_ops`; interrupt support is built around `ar2315_pci_irq_chip` and `ar2315_pci_irq_domain_ops`.

## Control Flow
Probe maps control and external-memory resources, resets the PCI bus, programs uncached access, waits for the bus to settle, runs `ar2315_pci_host_setup` to validate and program the host bridge BARs/command register, creates a linear IRQ domain, initializes interrupt masking/chaining, and registers a PCI controller with no usable I/O-port space. Config access toggles the controller between memory and configuration mode, clears abort state, reads or writes the emulated config window, and restores memory mode. The IRQ handler reads ISR/IMR, dispatches the first pending bit through the IRQ domain, and masks/acks through a small irq_chip.

## Dependencies
Depends on platform resources, AR2315-specific MMIO registers, generic IRQ-domain APIs, and direct DMA address translation rules tied to BAR1.

## Integration Points
This file is the full PCI host implementation for AR2315-class systems. Device drivers see its DMA offset through the arch DMA hooks and get interrupts through the created IRQ domain plus `pcibios_map_irq`.

## Risks
The controller does not support standard I/O ports, so the registered I/O resource is effectively empty and callers must use MMIO-capable devices. Config access depends on explicit switching between memory/config spaces and on abort-bit handling. DMA correctness depends on the fixed BAR1 offset convention.

## Test/Build Signals
Runtime signals include successful host self-detection, device enumeration on the single supported external slot, correct DMA behavior via BAR1 offset translation, and working external INTA/abort interrupt delivery through the domain.
