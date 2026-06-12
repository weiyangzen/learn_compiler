# Research: sources/linux/drivers/net/ethernet/sfc/mcdi_filters.h

## Purpose

`mcdi_filters.h` declares the firmware-backed RX filter, VLAN receive-mode, RSS context, and RFS-expiration interfaces used by EF10-style SFC NIC code. It also defines the driver-side state containers that make firmware-owned filter tables usable through Linux's smaller filter ID spaces.

## Important APIs and Data Structures

- `EFX_EF10_FILTER_DEV_UC_MAX` and `EFX_EF10_FILTER_DEV_MC_MAX` bound the shadowed unicast and multicast address lists.
- `enum efx_mcdi_filter_default_filters` assigns slots for broadcast, unicast/multicast defaults, and VXLAN/NVGRE/GENEVE IPv4/IPv6 default filters.
- `struct efx_mcdi_filter_vlan` records per-VLAN filter IDs for unicast addresses, multicast addresses, and default filters.
- `struct efx_mcdi_dev_addr` wraps an Ethernet address for the software shadows.
- `struct efx_mcdi_filter_table` stores supported match masks, RSS exclusivity, rwsem-protected software filter entries, device address shadows, promiscuous state, restore flags, multicast chaining support, VLAN filtering state, and the VLAN list.
- Public functions cover table probe/down/remove/restore, filter insert/remove/get/list/count, VLAN add/delete/find/cleanup, RSS push/pull/restore/free, and RFS expiration.

## Control Flow

The header defines the lifetime implied by the implementation: probe allocates and attaches a table, RX mode/VLAN/RSS calls operate while `efx->filter_state` is present, `efx_mcdi_filter_table_reset_mc_allocations()` marks firmware allocations stale after MC reboot, restore replays them, down removes firmware filters, and remove frees software state. Callers are expected to hold `efx->filter_sem` for operations that can race with table removal; individual entries are protected by the table rwsem.

## Dependencies

This header includes `net_driver.h`, `filter.h`, and `mcdi_pcol.h`. It depends on generic SFC filter types, netdevice/VLAN concepts, Linux list and rwsem primitives, RSS context private structures, and firmware parser-dispatch constants from the MCDI protocol header.

## Integration Points

The table structure is stored in `efx->filter_state` and used by NIC type operations for RX filter and RSS management. RX mode synchronization connects netdevice address lists and VLAN configuration to MCDI filters. RSS APIs integrate with ethtool RSS state and with the default `efx->rss_context`. RFS expiration is exposed when accelerated RFS is configured.

## Risks

The header documents important lock expectations only informally in comments; misuse by callers can race table teardown or corrupt filter state. The filter ID scheme assumes the table has `EFX_MCDI_FILTER_TBL_ROWS` rows and encodes match priority into IDs, so changes to match-count handling or row count affect ABI-like behavior within the driver. Address-list limits force fallback to promiscuous modes when exceeded. `efx_mcdi_update_rx_scatter()` is a no-op inline, so callers must not assume it configures hardware scatter behavior.

## Test and Build Signals

Build signals are successful compilation of all users with `CONFIG_RFS_ACCEL` both enabled and disabled, and with firmware protocol constants available. Runtime signals include correct table lifetime, safe VLAN list management, filter ID limit/list behavior, RSS context push/pull, and RFS expiration calls returning consistent results.
