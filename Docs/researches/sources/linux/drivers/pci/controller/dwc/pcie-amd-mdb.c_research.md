# Research: sources/linux/drivers/pci/controller/dwc/pcie-amd-mdb.c

## Purpose
This file is the AMD MDB PCIe bridge root-complex glue driver for a DesignWare-based host. Its main value is MDB-specific TLP interrupt handling, split IRQ domains for root-complex events and legacy INTx, reset GPIO sequencing, and handoff to generic DWC host initialization.

## Important APIs/Data Structures
`struct amd_mdb_pcie` embeds `struct dw_pcie` and stores SLCR register base, INTx and MDB event IRQ domains, optional PERST# GPIO, and mapped INTx IRQ. IRQ chips `amd_mdb_intx_irq_chip` and `amd_mdb_event_irq_chip` mask/unmask by writing enable/disable SLCR registers. `intr_cause[]` maps selected MDB event hwirqs to warning strings.

## Control Flow
`amd_mdb_pcie_probe()` allocates state, sets `pci->dev`, parses a child `pcie*` node for reset GPIO, falls back to host-bridge reset GPIO when absent, and calls `amd_mdb_add_pcie_port()`.

`amd_mdb_add_pcie_port()` maps `"slcr"`, creates MDB and INTx IRQ domains from an `interrupt-controller` child, initializes and enables TLP interrupt bits, requests event/INTx handlers, sequences PERST# deassertion, sets host ops, and calls `dw_pcie_host_init()`.

Interrupt flow starts at the platform IRQ into `amd_mdb_pcie_event()`, which reads pending unmasked SLCR status, dispatches each set bit into the MDB domain, and clears status. Named MDB events are handled by `amd_mdb_pcie_intr_handler()` with warning logs. The INTx aggregate event maps to `dw_pcie_rp_intx()`, which decodes the INTx assert field and dispatches through the INTx domain.

## Dependencies
The driver depends on IRQ domain APIs, GPIO descriptors, platform IRQ/resource lookup, DT child nodes, raw spinlocks in the DWC root-port state, and the generic DWC host core. The compatible string is `"amd,versal2-mdb-host"`.

## Integration Points
The only DWC host callback table is currently empty; integration is primarily through `dw_pcie_host_init()` after MDB interrupt and reset setup. PCI legacy interrupt routing is exposed as a DOMAIN_BUS_WIRED INTx domain, while event causes use DOMAIN_BUS_NEXUS.

## Risks
Interrupt ordering matters: all TLP interrupts are disabled, pending bits cleared, and then enabled before IRQ requests complete. Domain cleanup is handled on setup failure but no remove path is present for normal device removal. Error events only log warnings; comments note future AER integration. The source snapshot contains a duplicated `amd_mdb_pcie_init_irq_domains()` function header, which is a direct build-risk signal.

## Test/Build Signals
Build should catch the duplicate function signature. Runtime signals include creation of both IRQ domains, mapping of named MDB hwirqs, successful main platform IRQ request, INTx dispatch through `generic_handle_domain_irq()`, PERST# deassert delays, and successful `dw_pcie_host_init()` enumeration after interrupt setup.
