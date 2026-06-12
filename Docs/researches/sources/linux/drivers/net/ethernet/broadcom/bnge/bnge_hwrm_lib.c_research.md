# Research: sources/linux/drivers/net/ethernet/broadcom/bnge/bnge_hwrm_lib.c

## Purpose
`bnge_hwrm_lib.c` is the higher-level firmware command library for BNGE. It builds HWRM commands for device version discovery, driver registration, resource/capability queries, backing-store setup, ring and VNIC management, L2 filtering, PHY/link configuration, TPA, stats contexts, and port/function statistics.

## Important APIs/Data Structures
- Firmware discovery and registration: `bnge_hwrm_ver_get()`, `bnge_hwrm_nvm_dev_info()`, `bnge_hwrm_func_reset()`, `bnge_hwrm_fw_set_time()`, `bnge_hwrm_func_drv_rgtr()`, and `bnge_hwrm_func_drv_unrgtr()`.
- Resource/capability APIs: `bnge_hwrm_func_qcfg()`, `bnge_hwrm_func_resc_qcaps()`, `bnge_hwrm_func_qcaps()`, `bnge_hwrm_vnic_qcaps()`, `bnge_hwrm_queue_qportcfg()`, and `bnge_hwrm_reserve_rings()`.
- Backing-store APIs: `bnge_hwrm_func_backing_store_qcaps()` and `bnge_hwrm_func_backing_store()` populate/configure `struct bnge_ctx_mem_type`.
- VNIC/RSS/filter APIs: `bnge_hwrm_vnic_alloc()`, `bnge_hwrm_vnic_cfg()`, `bnge_hwrm_vnic_set_rss()`, `bnge_hwrm_vnic_set_hds()`, `bnge_hwrm_l2_filter_alloc()`, `bnge_hwrm_l2_filter_free()`, and `bnge_hwrm_cfa_l2_set_rx_mask()`.
- Ring/stat/link APIs: `hwrm_ring_alloc_send_msg()`, `hwrm_ring_free_send_msg()`, `bnge_hwrm_stat_ctx_alloc()`, `bnge_hwrm_set_link_setting()`, `bnge_update_link()`, `bnge_hwrm_set_pause()`, and qstats functions.

## Control Flow
Most functions follow a common pattern: allocate a typed HWRM request, fill enables/flags and IDs from `struct bnge_dev` or `struct bnge_net`, optionally hold the response, send through `bnge_hwrm_req_send()`, copy response data into driver state, and drop the request. Startup flow typically calls version/capability queries first, then resource reservation, context-memory capabilities and configuration, queue configuration, and netdev allocation. Open flow uses this library to allocate stats contexts, firmware rings, VNICs, RSS contexts, filters, TPA, and link settings. Close flow frees filters, VNICs, RSS contexts, rings, and stats contexts.

## Dependencies
- Depends on `bnge_hwrm.c` transport and `bnge_hwrm.h` request lifecycle APIs.
- Uses HSI request/response structs and firmware constants from `<linux/bnge/hsi.h>`.
- Depends on `bnge.h` for device-wide flags/caps/state, `bnge_netdev.h` for rings/VNICs/stats, `bnge_rmem.h` for backing-store page descriptors, and `bnge_resc.h` for RSS context sizing.
- Uses Linux networking helpers for VLAN/queues, PCI resource sizes, DMA addresses, and endian conversions.

## Integration Points
- `bnge_netdev.c` calls ring/VNIC/stats/filter/TPA helpers during open and close.
- `bnge_link.c` supplies the common PHY config builders used by `bnge_hwrm_set_link_setting()` and `bnge_hwrm_set_pause()`.
- `bnge_resc.c` uses resource query and ring reservation helpers to size netdev and auxiliary/RoCE resources.
- `bnge_rmem.c` consumes backing-store qcaps results and calls `bnge_hwrm_func_backing_store()` after allocating context pages.
- RSS table setup integrates with `bnge_fill_hw_rss_tbl()` from netdev before HWRM RSS config.

## Risks
- Many commands update persistent driver state from firmware responses; partial failures can leave caps, resource counts, or IDs stale if callers do not unwind correctly.
- Ring allocation order is firmware-sensitive because completion, RX, TX, aggregate, and notification queues reference each other by firmware IDs.
- `bnge_hwrm_vnic_set_rss()` loops across RSS contexts using a held request; wrong context count or DMA table stride can configure invalid RSS indirection.
- Link update can trigger a corrective `PHY_CFG` if advertised speeds are no longer supported, so link events can cause firmware writes while under netdev locking.
- Optional stats and capability paths often degrade gracefully; tests must distinguish acceptable `-EOPNOTSUPP` from real missing stats or resource failures.

## Test/Build Signals
- Probe should log firmware/HWRM versions, populate `bd->fw_cap`, `bd->hw_resc`, `bd->pf`, queue IDs, and PHY capabilities without HWRM errors.
- Open/close cycles should allocate and free all firmware rings, VNICs, RSS contexts, stats contexts, and filters without leaks or invalid IDs.
- Link tests should cover autoneg, forced speed, pause changes, module status, FEC reporting, and async link events.
- Traffic tests should verify RSS distribution, multicast/unicast filter updates, VLAN strip/insert capability, TPA/GRO/LRO configuration, and port/ring stats.
