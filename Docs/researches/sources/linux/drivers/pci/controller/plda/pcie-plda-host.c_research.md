# Research: sources/linux/drivers/pci/controller/plda/pcie-plda-host.c

## Purpose
This file provides the reusable host-controller support for PLDA PCIe XpressRich root ports. It centralizes ECAM mapping, MSI allocation, INTx/event IRQ domains, ATR window programming, host bridge setup, and teardown for platform drivers such as Microchip and StarFive.

## Important APIs/data structures
- `plda_pcie_map_bus()` maps PCI config accesses through `struct plda_pcie_rp::config_base`.
- `plda_init_interrupts()` creates event, INTx, and MSI domains and attaches chained handlers.
- `plda_pcie_setup_window()` programs outbound AXI-to-PCIe address translation entries.
- `plda_pcie_setup_iomems()` walks host bridge windows and maps memory resources.
- `plda_pcie_host_init()` and `plda_pcie_host_deinit()` provide the high-level host lifecycle.
- `plda_msi_bottom_irq_chip`, `plda_intx_irq_chip`, and `plda_event_irq_chip` implement per-domain IRQ operations.

## Control flow
`plda_pcie_host_init()` maps `apb` and `cfg` resources, allocates a host bridge, invokes optional platform `host_init()`, programs config and memory ATR windows, initializes default MSI settings, installs interrupt handling, and calls `pci_host_probe()`. Interrupt handling starts at one parent platform IRQ, demultiplexes event bits through `plda_handle_event()`, and then chains MSI and INTx events to `plda_handle_msi()` and `plda_handle_intx()`. MSI allocation is serialized by `plda_msi.lock` and uses a bitmap of hardware vectors.

## Dependencies
- Depends on register definitions and data structures in `pcie-plda.h`.
- Uses Linux IRQ domains, MSI parent-domain helpers, chained IRQ handlers, and generic PCI host bridge APIs.
- Expects an OF child interrupt-controller node for event and INTx domains.
- Platform drivers must populate `dev`, `num_events`, `events_bitmap`, and the `struct plda_event` INTx/MSI event numbers.

## Integration points
- Exported with GPL symbols for PLDA platform drivers.
- `struct plda_pcie_host_ops` lets platform code run hardware-specific initialization and deinitialization around the generic host path.
- `struct plda_event_ops` lets platform code replace generic `ISTATUS_LOCAL` event decoding.
- Host bridge `sysdata` points at `struct plda_pcie_rp`, so config operations can reach PLDA state.

## Risks
- IRQ domain cleanup assumes chained handlers and domains were fully initialized; partial init failures need careful path coverage.
- MSI supports a fixed bitmap sized by `PLDA_MAX_NUM_MSI_IRQS`; platform-provided vector counts must not exceed that capacity.
- Event numbering requires translation between compact logical events and sparse hardware bits, especially around INTx occupying four bits.
- ATR programming assumes power-of-two sized resources because it uses `ilog2(size) - 1`.

## Test/build signals
- Build with PLDA host users such as StarFive or Microchip to cover exported symbols.
- Runtime verification should include config-space reads, memory BAR assignment, INTx, MSI/MSI-X, and event interrupt masking/acknowledge paths.
- Failure logs for missing interrupt controller nodes, failed mappings, or failed host probe are useful integration indicators.
