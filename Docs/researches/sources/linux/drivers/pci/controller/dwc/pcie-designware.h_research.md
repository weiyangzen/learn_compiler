# Research: sources/linux/drivers/pci/controller/dwc/pcie-designware.h

## Purpose
This header is the central contract for Linux Synopsys DesignWare PCIe controller support. It defines shared register offsets, bit fields, capability helpers, Root Port and Endpoint state objects, glue-driver callback tables, and exported core helper prototypes used by the DWC host, endpoint, debugfs, eDMA, iATU, MSI, and power-management code.

## Important APIs/data structures
The main data structures are `struct dw_pcie`, `struct dw_pcie_rp`, and `struct dw_pcie_ep`. `struct dw_pcie` owns DBI/DBI2/iATU/ELBI mappings, lane and speed data, eDMA state, clock/reset bulk arrays, feature bits, L1SS/PTM/debugfs state, and embedded Root Port and Endpoint objects. `struct dw_pcie_rp` tracks host bridge, MSI domains, CFG0/IO windows, native ECAM state, message ATU support, and host callbacks. `struct dw_pcie_ep` tracks EPC state, function list, inbound/outbound window maps, MSI mapping state, and endpoint callbacks.

Callback tables are `struct dw_pcie_ops`, `struct dw_pcie_host_ops`, and `struct dw_pcie_ep_ops`. Inline APIs wrap DBI/DBI2 reads and writes, endpoint per-function DBI offsets, DBI read-only write enable, link start/stop, LTSSM status, and host/EP stubs when Kconfig support is disabled.

## Control flow
Platform drivers populate `struct dw_pcie`, assign `pci->ops`, then call `dw_pcie_host_init()` or `dw_pcie_ep_init()`. The core code later calls glue callbacks for link state, LTSSM, DBI access quirks, host initialization/deinitialization, MSI setup, endpoint pre-init/init, IRQ raising, and endpoint feature discovery.

The header also centralizes DWC register programming vocabulary: Port Logic, MSI, iATU viewport/unroll, eDMA, CDM checker, RASDES counters, PTM, Gen3 equalization, Gen4 lane margining, and coherency registers.

## Dependencies
It depends on Linux PCI, ECAM, MSI, IRQ, clocks, resets, GPIO consumers, DMA/eDMA, endpoint controller/function headers, bitfield helpers, and the local PCI core header.

## Integration points
Every DWC glue driver in this group includes this header. The prototypes declared here integrate with companion core implementation files that perform resource discovery, iATU programming, MSI domain management, endpoint controller registration, debugfs setup, suspend/resume, and DWC link setup.

## Risks
Many definitions are hardware ABI. Incorrect bit fields or callback contracts can break all DWC controllers. The inline stubs return success when host or endpoint support is disabled, so callers must also guard mode-specific code with Kconfig checks. DBI read-only write enable must be paired carefully to avoid leaving protected config space writable.

## Test/build signals
Build signals are compile coverage from all DWC host and endpoint platform drivers. Runtime signals include successful DBI access, iATU detection, MSI setup, link training through `dw_pcie_start_link()`, endpoint EPC creation, and debugfs/PTM/RASDES entries when enabled.
