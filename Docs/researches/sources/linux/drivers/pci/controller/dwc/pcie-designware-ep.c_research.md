# Research: sources/linux/drivers/pci/controller/dwc/pcie-designware-ep.c

## Purpose
This file is the generic Synopsys DesignWare PCIe endpoint controller implementation. It adapts DWC DBI/iATU hardware to the Linux PCI endpoint-controller API: endpoint headers, BAR setup/teardown, inbound/outbound address translation, MSI/MSI-X generation, endpoint start/stop, non-sticky register reinitialization, and endpoint resource allocation.

## Important APIs/Data Structures
The central state is `struct dw_pcie_ep`, owned by `struct dw_pcie` and populated by glue drivers. Per-function state is `struct dw_pcie_ep_func`, found by `dw_pcie_ep_get_func_from_ep()`, and tracks MSI/MSI-X capability offsets, active BAR pointers, and inbound iATU window mappings.

The exported APIs include `dw_pcie_ep_init()`, `dw_pcie_ep_init_registers()`, `dw_pcie_ep_deinit()`, `dw_pcie_ep_cleanup()`, `dw_pcie_ep_linkup()`, `dw_pcie_ep_linkdown()`, `dw_pcie_ep_raise_intx_irq()`, `dw_pcie_ep_raise_msi_irq()`, `dw_pcie_ep_raise_msix_irq()`, `dw_pcie_ep_raise_msix_irq_doorbell()`, and `dw_pcie_ep_reset_bar()`.

## Control Flow
`dw_pcie_ep_init()` creates the EPC device, reads generic DWC resources and endpoint address space, runs optional pre-init, initializes EPC memory, and reserves an MSI/MSI-X scratch page. `dw_pcie_ep_init_registers()` verifies EP header type, detects version/iATU/eDMA, allocates inbound/outbound bitmaps, creates per-function state, runs glue `.init`, disables BARs, adjusts PTM capabilities, initializes non-sticky registers, and creates debugfs.

BAR setup goes through `dw_pcie_ep_set_bar()`: it validates 64-bit BAR pairing, supports fixed/programmable/resizable BARs, handles dynamic BAR remap updates, and programs inbound iATU either in BAR-match mode or address-match submap mode. Outbound mappings are allocated with `dw_pcie_ep_outbound_atu()`. MSI writes reuse a persistent outbound iATU mapping when possible; MSI-X uses table data or a doorbell method.

## Dependencies
The file depends on Linux PCI EPC/EPF frameworks, DWC common helpers, iATU programming, eDMA detection, debugfs support, Device Tree endpoint resources, and glue-provided `dw_pcie_ep_ops`.

## Integration Points
Glue drivers provide feature tables, IRQ raising behavior, DBI offsets, pre-init/init hooks, and sometimes special INTx behavior. EPF drivers interact only through the EPC ops table, while this file translates those requests into DWC DBI and iATU operations.

## Risks
iATU window exhaustion is a common failure mode for BAR submaps and outbound mappings. Reprogramming iATU while transactions are in flight is unsafe; MSI mapping is deliberately retained across raises to reduce this risk. BAR submap validation must prevent partial mappings. Non-sticky registers must be restored on link-down for platforms without PERST#. The source snapshot contains duplicated local declarations in inbound and MSI-X code, which are build-risk signals.

## Test/Build Signals
Build with endpoint support and representative glue drivers. Runtime signals include successful EPC creation, address-space initialization, endpoint header programming, BAR set/clear cycles, dynamic BAR remap behavior, MSI/MSI-X delivery, link-up/link-down EPF notifications, eDMA detection tolerance, and clean endpoint cleanup/deinit paths.
