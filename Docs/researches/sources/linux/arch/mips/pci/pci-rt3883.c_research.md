# Research: sources/linux/arch/mips/pci/pci-rt3883.c

## Purpose
This file implements combined PCI and PCIe host support for the Ralink RT3883/RT3662 class. It probes the controller from DT, determines whether PCI, PCIe, or both are present, initializes clocks/resets, provides config-space access, creates an interrupt domain for PCI controller interrupts, and registers the host bridge.

## Important APIs/data structures
- `struct rt3883_pci_controller`: aggregates mapped registers, interrupt-domain state, resources, PCI controller, and PCIe readiness.
- `rt3883_pci_irq_handler()`, `rt3883_pci_irq_init()`: chained interrupt handling and IRQ-domain setup.
- `rt3883_pci_config_read()` / `rt3883_pci_config_write()`: config-space accessors with PCIe readiness gating for bus 1.
- `rt3883_pci_preinit()`: SoC clock/reset/pad setup and PCIe link readiness detection.
- `rt3883_pci_probe()`: main probe routine.

## Control flow
Probe allocates `rt3883_pci_controller`, maps the register block, discovers the child interrupt-controller node and child PCI host-bridge node from DT, then inspects available PCI child nodes to infer mode bits for PCI and/or PCIe from their slots. `rt3883_pci_preinit()` manipulates system-control registers to reset PCIe, configure pad drive and clock generation, enable host/RC mode, wait for stabilization, program the P2P bridge device number, check for PCIe link-up, and disable PCIe if link training failed. Back in probe, the code assigns `pci_ops`, loads OF ranges, programs MEM/IO base registers and both PCI/PCIe root-port BAR/class/subsystem identity blocks, initializes the IRQ domain/chained handler, enables command bits in the PCIe config space, and then registers the controller.

## Dependencies
- Ralink RT3883 and system-controller register headers.
- Linux IRQ domain, OF PCI, and platform-driver infrastructure.
- Common MIPS PCI range loading/registration.

## Integration points
- DT structure is central: the code expects both an interrupt-controller child and a PCI host-bridge child under the platform node.
- Uses the common MIPS PCI layer by filling `rpc->pci_controller`.
- `generic_handle_domain_irq()` dispatches controller-level interrupt bits into the created linear IRQ domain.

## Risks
- Mode detection relies on child PCI slot numbers in DT; missing or atypical child nodes cause probe failure.
- PCIe readiness is determined by a single status bit after fixed delays, so timing-sensitive hardware could be misclassified.
- If link-up fails, the code partially tears down PCIe clocks but still continues with mixed-mode assumptions derived earlier.
- Interrupt setup uses chained handling and a custom domain; incorrect DT IRQ wiring would break all downstream device interrupts.

## Test/build signals
- Runtime logs show the chosen mode string and errors for missing DT children or inability to determine mode.
- Successful initialization should create a working IRQ domain and a registered host controller with both PCI and/or PCIe devices discoverable according to DT.
- PCIe bus 1 reads return `PCIBIOS_DEVICE_NOT_FOUND` when `pcie_ready` is false, a useful runtime signature during failure analysis.
