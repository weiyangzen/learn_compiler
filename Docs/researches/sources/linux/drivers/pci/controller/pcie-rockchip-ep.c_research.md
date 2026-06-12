# Research: sources/linux/drivers/pci/controller/pcie-rockchip-ep.c

## Purpose
This file implements the Rockchip RK3399 PCIe endpoint-controller driver. It exposes `pci_epc_ops` for endpoint functions, programs endpoint BARs and outbound/inbound address translation, raises INTx/MSI interrupts, and manages endpoint link training including optional PERST# GPIO handling.

## Important APIs/Data Structures
`struct rockchip_pcie_ep` wraps the shared `struct rockchip_pcie`, the EPC device, outbound region bitmap/address table, a reserved IRQ outbound window, PERST# IRQ state, link state, and a delayed link-training work item. The primary integration surface is `rockchip_pcie_epc_ops`, including `write_header`, `set_bar`, `clear_bar`, `align_addr`, `map_addr`, `unmap_addr`, `set_msi`, `get_msi`, `raise_irq`, `start`, `stop`, and `get_features`.

## Control Flow
`rockchip_pcie_ep_probe()` allocates private state, creates the EPC, parses resources, initializes outbound memory windows, enables clocks, initializes the common port in endpoint mode, hides the broken MSI-X capability, enables function 0, notifies EPC initialization, and sets up PERST# IRQ handling. `start()` enables the selected function bitmap and starts link training; without a PERST GPIO it schedules the delayed worker immediately. The worker waits for Gen1 training, optionally retrains to Gen2, verifies link-up, calls `pci_epc_linkup()`, and reschedules on failure. BAR setup computes aperture/control bits and programs inbound BAR address registers. MSI and INTx raises program or reuse an outbound IRQ window and then emit the required write/message side effect.

## Dependencies
The endpoint driver depends on `pcie-rockchip.h` and shared helpers in `pcie-rockchip.c` for DT parsing, clocks, resets, PHY, and register access. It integrates with the Linux PCI endpoint framework (`pci_epc`, `pci_epf`, `pci_epc_mem_*`) and uses workqueues, GPIO, and IRQ APIs.

## Integration Points
Endpoint functions bind through configfs/EPF to the EPC created here. Host-visible config headers are written into function config spaces using `ROCKCHIP_PCIE_EP_FUNC_BASE(fn)`. Address translation windows are tied to the memory windows initialized from `mem-base`, and PERST# notifications translate into `pci_epc_linkdown()`/`pci_epc_linkup()` calls.

## Risks
Outbound regions are selected from the physical address, so overlapping or reused 1 MiB windows can return `-EBUSY`. MSI-X is intentionally hidden because hardware advertises a broken capability. INTx toggling uses a fixed 1 ms delay based on vague timing guidance. Link training retries indefinitely at 5 ms intervals until success or PERST assertion. The code ignores virtual function arguments, so SR-IOV expectations would need separate support.

## Test/Build Signals
Build requires endpoint framework support and Rockchip common helpers. Runtime signals include EPC creation failure, outbound memory allocation failure, PHY/clock init errors, and `link up` messages with negotiated speed/width. Functional tests should bind an EPF test function, enumerate it from a host, exercise BAR mappings, MSI, INTx, link reset through PERST#, and stop/start sequencing.
