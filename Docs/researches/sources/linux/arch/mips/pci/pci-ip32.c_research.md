# Research: sources/linux/arch/mips/pci/pci-ip32.c

## Purpose
This file initializes PCI support for the SGI O2/IP32 platform using the MACE bridge. It defines the host bridge resources, installs an error interrupt handler for bridge faults, extends the global resource trees, and registers the controller with the MIPS PCI core.

## Important APIs/data structures
- `macepci_error()`: IRQ handler for MACE PCI bridge fault conditions.
- `struct resource mace_pci_mem_resource`, `mace_pci_io_resource`: platform PCI apertures, with 32-bit and 64-bit variants.
- `struct pci_controller mace_pci_controller`: SGI O2 PCI host bridge descriptor.
- `extern struct pci_ops mace_pci_ops`: config-space operations provided elsewhere.

## Control flow
At `arch_initcall` time `mace_init()` sets `PCIBIOS_MIN_IO`, clears stale bridge error state, enables bridge control bits, prints the MACE revision, requests the bridge error IRQ, extends `iomem_resource`/`ioport_resource` to reflect the platform PCI reach, and registers `mace_pci_controller`. Separately, `macepci_error()` decodes the bridge error/status bits on each interrupt, prints a message for each active condition, clears the handled bits in the hardware error register, and returns `IRQ_HANDLED`.

## Dependencies
- IP32 MACE hardware definitions and interrupt numbers from `asm/ip32/*`.
- Linux IRQ APIs, PCI core types, and generic MIPS `register_pci_controller()`.
- An external MACE PCI ops implementation.

## Integration points
- Hooks into the architecture init sequence with `arch_initcall(mace_init)`.
- Updates global `iomem_resource` and `ioport_resource`, affecting later resource allocation by the generic PCI layer.
- Relies on low-level MACE register mappings exposed through the global `mace` pointer.

## Risks
- The bridge error handler only logs and clears conditions; severe bridge errors are not escalated beyond comments questioning whether panic-worthy cases exist.
- `request_irq()` is wrapped in `BUG_ON`, so IRQ registration failure crashes the kernel.
- Resource ranges differ for 32-bit vs 64-bit builds, so wrong build/runtime assumptions could skew offsets or reachable PCI memory.

## Test/build signals
- Runtime logs should print `MACE PCI rev ...` during initialization.
- Error-path validation can use the `MACE PCI error` interrupt line and the printed fault-class messages.
- Successful probe should yield a registered PCI root bus using the MACE resources and offsets.
