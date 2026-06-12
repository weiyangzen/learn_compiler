# Research: sources/linux/drivers/net/ethernet/cisco/enic/vnic_dev.c

## Purpose
This file is the generic Cisco vNIC device/firmware command layer. It discovers BAR resources, manages coherent descriptor rings, implements devcmd1/devcmd2 command transports, exposes firmware operations, caches notify/stats/FW-info buffers, and registers/unregisters `struct vnic_dev` instances.

## Important APIs/Data Structures
- Resource APIs: `vnic_dev_register()`, `vnic_dev_unregister()`, `vnic_dev_get_res_count()`, and `vnic_dev_get_res()`.
- Ring APIs: `vnic_dev_alloc_desc_ring()`, `vnic_dev_free_desc_ring()`, and `vnic_dev_clear_desc_ring()`.
- Command APIs: `vnic_devcmd_init()`, `vnic_dev_cmd()`, proxy start/end, and many wrappers for init/open/enable/reset/filter/RSS/overlay/status operations.
- Internal transports `_vnic_dev_cmd()` for MMIO devcmd1 and `_vnic_dev_cmd2()` for WQ/result-ring devcmd2.

## Control Flow
Registration discovers resource entries from BAR0 headers and stores per-resource base/count data. Command initialization prefers devcmd2 if present, falls back to devcmd1, and stores a function pointer for later commands. Command wrappers load `vdev->args`, issue the transport, poll for completion unless NOWAIT, copy results back, and translate firmware error codes to negative Linux errors. Unregister frees notify/stats/FW-info DMA buffers, tears down devcmd2, and releases the vNIC object.

## Dependencies
Depends on `vnic_resource.h`, `vnic_devcmd.h`, `vnic_wq.h`, `vnic_stats.h`, PCI coherent DMA, MMIO read/write helpers, delays, Ethernet address definitions, and ENIC logging macros.

## Integration Points
Every ENIC firmware interaction funnels through this layer: configuration reads, queue resource lookup, interrupt conversion, packet filters, VLAN/RSS/NIC settings, overlay offloads, classifier filters, and lifecycle state transitions. Generic queue objects use its descriptor-ring allocator.

## Risks
Firmware command paths are timing and ordering sensitive; barriers around MMIO args and posted indexes are required. The notify checksum loop assumes firmware eventually publishes a consistent block. Resource discovery bounds checks only known resource types, so new resource types need explicit validation rules.

## Test/Build Signals
Build validates exported symbols and command wrappers. Runtime signals include warnings when devcmd2 falls back to devcmd1, timeout/busy/error logs from commands, and successful FW info/stats/notify buffer operations.
