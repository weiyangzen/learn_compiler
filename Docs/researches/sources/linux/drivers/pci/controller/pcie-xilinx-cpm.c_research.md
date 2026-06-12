# Research: sources/linux/drivers/pci/controller/pcie-xilinx-cpm.c

## Purpose
This file implements the Xilinx Versal CPM/CPM5 PCIe host bridge driver. It maps ECAM config space, initializes CPM bridge registers, creates event and INTx IRQ domains, handles CPM/SLCR interrupt routing, and probes variant-specific host blocks.

## Important APIs/Data Structures
`struct xilinx_cpm_pcie` stores device state, bridge and CPM SLCR MMIO bases, INTx and event domains, ECAM config window, IRQ numbers, spinlock, and variant pointer. `struct xilinx_cpm_variant` distinguishes CPM, CPM5, CPM5 host1, and CPM5NC behavior through version and SLCR interrupt offsets. Interrupt chips include `xilinx_cpm_leg_irq_chip` for INTx and `xilinx_cpm_event_irq_chip` for root-complex events.

## Control Flow
`xilinx_cpm_pcie_probe()` creates a host bridge, loads variant data, optionally initializes IRQ domains, finds the bus range, maps CPM/ECAM resources, initializes bridge interrupt and bridge-enable registers, sets up IRQ mappings/handlers, then calls `pci_host_probe()` with generic ECAM ops. Event flow reads `IDR & IMR`, dispatches each set bit through the event domain, clears bridge status, and clears variant-specific CPM SLCR status registers. INTx flow decodes `IDRN` bits and dispatches the wired domain. CPM5NC skips local interrupt initialization and bridge register setup.

## Dependencies
The driver depends on generic PCI ECAM helpers, PCI host bridge APIs, IRQ domains/chained IRQs, OF platform resources, and shared interrupt number macros from `pcie-xilinx-common.h`.

## Integration Points
Device tree compatible strings map to `cpm_host`, `cpm5_host`, `cpm5_host1`, or `cpm5n_host`. Resources named `cpm_slcr`, `cfg`, and for CPM5 `cpm_csr` supply MMIO bases. The PCI core sees `bridge->sysdata = port->cfg` and generic ECAM config ops. Error interrupts are requested as separate Linux IRQs created from the event domain, while the platform IRQ is used as the parent chained event source.

## Risks
Interrupt masking uses shared bridge registers protected by a raw spinlock; missing locking would race event/INTx mask changes. Variant offsets must match the selected compatible or SLCR clearing/enabling touches the wrong status bits. CPM5NC intentionally bypasses interrupt setup, so functionality depends on platform expectations. The driver assumes a bus resource exists before ECAM creation.

## Test/Build Signals
Build requires `pcie-xilinx-common.h` symbols and PCI ECAM support. Runtime signals include link up/down info, IRQ-domain allocation failures, interrupt mapping/request failures, and parsing DT failures. Tests should cover all compatible variants, INTx dispatch, each root-complex event message, ECAM enumeration, and cleanup paths after `pci_host_probe()` failure.
