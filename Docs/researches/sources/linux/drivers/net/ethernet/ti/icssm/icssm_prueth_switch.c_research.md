# Research: sources/linux/drivers/net/ethernet/ti/icssm/icssm_prueth_switch.c

## Purpose
`icssm_prueth_switch.c` implements ICSSM switch-mode support. It defines switch-specific queue memory maps, initializes switch host and port firmware tables, manages the shared-RAM FDB, performs host/PRU FDB locking, schedules deferred FDB learning/purge work, and boots or shuts down both PRU switch firmwares.

## Important APIs/Data Structures
- Exports `sw_queue_infos`, the switch-mode queue geometry used by core TX/RX code.
- Internal `rx_queue_infos` describes switch-mode receive queue context for host and physical ports.
- `struct icssm_prueth_sw_fdb_work` carries deferred FDB learn or purge work plus a netdevice reference tracker.
- FDB helper macros address `fdb_tbl->index_a` and `fdb_tbl->mac_tbl_a`.
- Public functions include FDB table init/free, FDB add/delete/learn/purge, switch host config, switch EMAC config, PRU boot, and PRU shutdown.

## Control Flow
Switch open first calls `icssm_prueth_sw_emac_config` to configure a physical port if not already configured, then initializes the FDB table on first port open. Host config writes host queue tables into DRAM1. Port config writes the port MAC, TX/RX queue-info arrays, descriptor offsets, buffer offsets, queue sizes, and queue descriptors, then sets the emac's RX and TX queue descriptor pointers. On first switch open, both PRUs receive C28/C30 constant-table mappings and both switch firmwares are loaded and booted.

FDB insertion takes `host_lock`, waits for PRU locks to clear, rejects own MAC addresses, hashes the target MAC, finds sorted insertion position within the hash bucket, shifts table entries left or right if needed, writes MAC/age/port/static/active flags, increments bucket and total counts, and releases the lock. Deletion finds the bucket entry, shifts the remainder of the bucket left, clears the final active flag, decrements counts, and unlocks. Learning and purge are queued onto `system_long_wq` from atomic contexts and execute under RTNL.

## Dependencies
Depends on Linux remoteproc, workqueue, netdevice reference tracking, Ethernet helpers, and switchdev types. It uses shared definitions from `icssm_prueth.h`, `icssm_prueth_switch.h`, `icssm_prueth_fdb_tbl.h`, and memory-map constants from `icssm_switch.h`.

## Integration Points
Called from the core EMAC open/stop, TX/RX, and switch-mode paths in `icssm_prueth.c`. Called by `icssm_switchdev.c` when switchdev reports static FDB adds/deletes and STP-triggered purge events. Firmware observes queue tables, FDB arrays, STP/flood bytes, and arbitration locks in shared RAM/DRAM.

## Risks
The FDB table is sorted per hash bucket but stored in one shared flat array; shifting entries must update affected bucket indexes exactly. `total_entries` is host-only and can become inconsistent if firmware or host purge behavior diverges from assumptions. FDB locking uses a short polling timeout, so firmware lock delays produce host add/delete failure. The purge path clears inactive flags and decrements bucket counts without compacting table entries, which is a behavioral detail future FDB search/insert changes must preserve or repair. Switch mode assumes both PRUs and both port contexts are available. Duplicate-looking lines in host/FDB init are harmless functionally but are useful review signals.

## Test/Build Signals
Build requires switchdev, remoteproc, and the ICSSM private headers. Runtime coverage should include bridge switch mode with both PRUs booting, static FDB offload add/delete, dynamic learning on RX packets, purge on STP state change, table-full handling, lock timeout diagnostics, and shutdown when the last switch-mode port closes.
