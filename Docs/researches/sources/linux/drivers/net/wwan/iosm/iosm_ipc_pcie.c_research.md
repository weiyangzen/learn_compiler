# Research: sources/linux/drivers/net/wwan/iosm/iosm_ipc_pcie.c

## Purpose
This file is the IOSM PCI driver entry point. It probes Intel modem PCIe devices, maps BAR resources, configures DMA/MSI/ASPM/PM behavior, initializes IMEM, and provides DMA/SKB helpers for the rest of the driver.

## Important APIs/Data Structures
Driver-visible exports include `ipc_pcie_check_aspm_enabled`, `ipc_pcie_check_data_link_active`, `ipc_pcie_config_aspm`, `ipc_pcie_suspend`, `ipc_pcie_resume`, `ipc_pcie_addr_map`, `ipc_pcie_addr_unmap`, `ipc_pcie_alloc_local_skb`, `ipc_pcie_alloc_skb`, and `ipc_pcie_kfree_skb`. The file registers `iosm_ipc_driver` and handles module init/exit plus hibernation notifier unregister/register.

## Control Flow
Probe allocates `iosm_pcie`, enables the PCI device, sets 64-bit DMA mask, reads BIOS RTD3 mode via ACPI DSM, maps doorbell and scratchpad BARs, acquires MSI, enables bus mastering/LTR, and initializes IMEM. Remove cleans IMEM, IRQs, BAR mappings, regions, PCI device, and heap state. PM callbacks choose s2idle forced sleep/active or regular protocol suspend/resume based on BIOS mode.

## Dependencies
It uses Linux PCI, ACPI, module, suspend, DMA, SKB, and netlink headers; IOSM dependencies are IRQ, IMEM, protocol, and PCIe header definitions.

## Integration Points
Every lower layer hangs off `struct iosm_pcie`. IMEM receives the scratchpad MMIO mapping, IRQ uses doorbell registers, PM uses suspend bits, and protocol/MUX/port/flash use DMA SKB helpers.

## Risks
Probe error unwinding must match resources acquired. DMA mapping length/headroom must be consistent with later unmap. Suspend bit suppresses IRQ processing, so wrong PM path can drop events.

## Test/Build Signals
Signals include PCI IDs binding, BAR mappings succeeding, MSI acquired, IMEM init success, clean probe failure unwind, valid DMA map/unmap diagnostics, and suspend/resume logs without modem timeout uevents.
