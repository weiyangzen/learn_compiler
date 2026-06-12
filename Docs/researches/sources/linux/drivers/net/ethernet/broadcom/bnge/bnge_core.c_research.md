# Research: sources/linux/drivers/net/ethernet/broadcom/bnge/bnge_core.c

## Purpose
This file is the PCI core for the Broadcom ThorUltra `bng_en` driver. It owns PCI ID matching, device enable/disable, BAR mapping, devlink allocation, firmware registration, resource querying, default configuration setup, doorbell mapping, auxiliary RDMA setup, IRQ allocation, netdevice allocation, shutdown, and module registration.

## Important APIs/Data Structures
- `bnge_probe_one()` is the main PCI probe path.
- `bnge_remove_one()` reverses probe-time initialization.
- `bnge_shutdown()` handles PCI shutdown and power-off state.
- `bnge_fw_register_dev()` and `bnge_fw_unregister_dev()` coordinate HWRM version, reset, driver registration, resource query, and context memory.
- `bnge_pci_enable()`, `bnge_pci_disable()`, `bnge_map_db_bar()`, and `bnge_unmap_bars()` manage PCI resources.
- `bnge_pci_tbl` matches Broadcom device `0x1780` as `BCM57708`.

## Control Flow
Module initialization registers a PCI driver. Probe rejects bridges and devices without MSI-X, optionally FLRs devices in kdump, enables PCI resources, allocates devlink-backed `struct bnge_dev`, maps BAR0, initializes HWRM resources, registers with firmware, registers devlink, queries MSI-X capacity, initializes default auxiliary and netdevice configuration, maps the doorbell BAR, initializes auxiliary RDMA state, allocates IRQs, allocates the netdevice, adds the auxiliary RDMA device, and saves PCI state. Error labels unwind in reverse order. Remove deletes auxiliary RDMA, frees netdevice and IRQs, uninitializes configuration, unregisters devlink and firmware, cleans HWRM, unmaps BARs, frees devlink, and disables PCI.

## Dependencies
- Depends on Linux PCI, module, crash-dump helpers, and MSI-X capability fields.
- Depends on BNGE devlink, HWRM, HWRM library, link, netdevice, resource, IRQ, and auxiliary helper modules.
- Uses firmware command wrappers for version, reset, driver registration, resource capabilities, queue capabilities, and VNIC capabilities.

## Integration Points
- PCI match table is the hardware entry point for the entire BNGE driver.
- Calls `bnge_devlink_alloc()` before firmware setup so `struct bnge_dev` is devlink-private state.
- Calls HWRM/resource helpers to populate shared fields used by netdevice, ethtool, TX/RX, and auxiliary RDMA modules.
- Coordinates auxiliary RDMA with IRQ and netdevice setup so the auxiliary device sees usable resources.

## Risks
- Probe has a long staged initialization sequence; any new resource must be added with a correctly ordered unwind path.
- `dma_set_mask_and_coherent()` return value is not checked in this file, so DMA mask failure handling depends on platform behavior.
- Doorbell BAR mapping uses PCI BAR 2 and `bd->db_size`; incorrect firmware/resource data can prevent packet IO.
- Firmware registration and context memory ordering is strict: context memory is freed after function driver unregister.
- Shutdown only disables the PCI device and optionally enters D3hot on power-off; runtime state must already be quiesced elsewhere.

## Test/Build Signals
- Build coverage requires all `bng_en-y` objects and `CONFIG_BNGE`.
- Runtime signals include successful PCI probe for device `0x1780`, HWRM version/reset/registration success, devlink registration, doorbell BAR mapping, IRQ allocation, netdevice allocation, and clean remove after traffic.
- Negative tests should cover missing MSI-X, BAR mapping failure, firmware command failure, IRQ allocation failure, and auxiliary RDMA initialization failure.
