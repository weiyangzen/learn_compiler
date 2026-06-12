# Research: sources/linux/drivers/net/ethernet/sfc/mcdi_filters.c

## Purpose

`mcdi_filters.c` implements EF10-style firmware-managed RX filter and RSS context management over MCDI. Because firmware owns the hardware filter tables and returns 64-bit handles, the driver maintains a software hash table that maps Linux-visible filter IDs to saved filter specs and firmware handles. The file also synchronizes netdevice unicast/multicast/VLAN receive mode into automatic filters, restores filter/RSS state after MC reboot, supports accelerated RFS expiration, and manages shared or exclusive RSS contexts.

## Important APIs and Data Structures

- `struct efx_mcdi_filter_table` from `mcdi_filters.h` is the central state: supported firmware match masks, table lock, software entries, netdevice address shadows, promiscuous/overflow state, VLAN list, restoration flags, and RSS context policy.
- Each software table entry stores a pointer to `struct efx_filter_spec` plus private flag bits and a firmware `handle`.
- `efx_mcdi_filter_insert()`, `efx_mcdi_filter_remove_safe()`, `efx_mcdi_filter_get_safe()`, `efx_mcdi_filter_clear_rx()`, `efx_mcdi_filter_get_rx_ids()`, and `efx_mcdi_filter_count_rx_used()` expose filter-table operations.
- `efx_mcdi_filter_table_probe()`, `efx_mcdi_filter_table_down()`, `efx_mcdi_filter_table_remove()`, `efx_mcdi_filter_table_restore()`, and `efx_mcdi_filter_table_reset_mc_allocations()` manage lifetime and MC reboot recovery.
- VLAN/default-filter APIs include `efx_mcdi_filter_add_vlan()`, `efx_mcdi_filter_del_vlan()`, `efx_mcdi_filter_find_vlan()`, `efx_mcdi_filter_cleanup_vlans()`, and `efx_mcdi_filter_sync_rx_mode()`.
- RSS APIs include `efx_mcdi_rx_push_rss_context_config()`, `efx_mcdi_pf_rx_push_rss_config()`, `efx_mcdi_vf_rx_push_rss_config()`, `efx_mcdi_rx_pull_rss_context_config()`, `efx_mcdi_rx_restore_rss_contexts()`, and `efx_mcdi_push_default_indir_table()`.

## Control Flow

Probe allocates `struct efx_mcdi_filter_table`, queries firmware-supported normal and encapsulated RX match masks with `MC_CMD_GET_PARSER_DISP_INFO`, filters out masks the driver cannot map, disables VLAN filter features if required match patterns are unavailable, allocates the 8192-row software table, and attaches it to `efx->filter_state`.

Insertion converts `struct efx_filter_spec` match flags to firmware match bits, determines match priority, resolves any RSS context under `rss_lock`, and searches the software hash table up to `EFX_EF10_FILTER_SEARCH_LIMIT`. It decides whether to insert, subscribe, or replace in firmware based on exclusivity and existing matches. On success it saves or updates the software spec and firmware handle; for multicast recipients it can remove lower-priority recipients that should no longer receive the same traffic.

Removal validates the software ID, priority, and match-priority component, then either downgrades an over-auto filter back to automatic state or sends `MC_CMD_FILTER_OP` remove/unsubscribe for the stored handle. Automatic filter refresh uses mark-and-sweep: current VLAN/address/default filter IDs are marked `AUTO_OLD`, receive mode is reinserted or renewed, and `efx_mcdi_filter_remove_old()` deletes stale automatic filters.

`efx_mcdi_filter_sync_rx_mode()` copies netdevice unicast and multicast lists under `netif_addr_lock_bh()`, detects promiscuous/allmulti or list overflow, reacts to VLAN filtering changes, syncs each configured VLAN, and then removes old filters. VLAN sync installs specific address filters where possible, falls back to unicast or multicast default filters when necessary, and always attempts supported encap mismatch filters for VXLAN, NVGRE, and GENEVE.

RSS control allocates shared or exclusive firmware RSS contexts, programs indirection tables and Toeplitz keys, optionally enables UDP 4-tuple hashing, frees old contexts on replacement, pulls context configuration back from firmware, and restores ethtool RSS contexts after MC reboot. PF setup prefers exclusive contexts and falls back to shared contexts on non-user `-ENOBUFS`; VF setup only supports shared defaults unless user requests are rejected.

## Dependencies

The file includes `mcdi_filters.h`, `mcdi.h`, `nic.h`, and `rx_common.h`. It depends on `struct efx_filter_spec` helpers, netdevice address-list APIs, RSS/ethtool context APIs, `efx->filter_sem`, `efx->net_dev->ethtool->rss_lock`, RFS helpers under `CONFIG_RFS_ACCEL`, and MCDI commands such as `MC_CMD_FILTER_OP`, `MC_CMD_GET_PARSER_DISP_INFO`, `MC_CMD_RSS_CONTEXT_ALLOC/FREE/SET_TABLE/SET_KEY/GET_*`, and RSS context flag commands.

## Integration Points

This module is the firmware-backed implementation behind the driver's generic filter callbacks and RSS configuration hooks. It integrates with netdevice RX mode changes, VLAN feature changes, ethtool RSS configuration, accelerated RFS, MC reboot recovery, and queue/RSS spread changes. It uses the core MCDI RPC layer for all firmware operations and depends on capability checks such as `VXLAN_NVGRE`, `RX_RSS_LIMITED`, and `ADDITIONAL_RSS_MODES`.

## Risks

The software table is authoritative for Linux-visible IDs but firmware is authoritative for actual filters; MC reboot, failed replacement, or unsupported changed capabilities can desynchronize them. Pointer low bits are used as private entry flags, so saved specs must remain suitably aligned. Locking is layered across `efx->filter_sem`, `table->lock`, `rss_lock`, netdevice address locks, and RFS hash locks; incorrect ordering could deadlock. Automatic receive-mode fallback can broaden packet delivery to promiscuous/default filters when precise filters fail. RSS context restoration failures may leave filters with RSS requests that cannot be applied. Several fallback paths intentionally ignore some filter insertion failures, which is acceptable for best-effort receive mode but can hide degraded filtering.

## Test and Build Signals

Build signals include `CONFIG_RFS_ACCEL` and normal builds, plus firmware capability variants with and without encapsulation, VLAN filtering, additional RSS modes, and RSS limitations. Runtime test signals include parser-dispatch probe results, inserting/removing exact-match and default filters, multicast recipient replacement, VLAN add/delete and VLAN filtering toggles, promiscuous/allmulti/list-overflow behavior, MC reboot restoration, exclusive-to-shared RSS fallback, ethtool RSS context create/delete/pull, and RFS filter expiration.
