# Research: sources/linux/drivers/net/ethernet/ti/icssm/icssm_prueth_fdb_tbl.h

## Purpose
`icssm_prueth_fdb_tbl.h` defines the in-memory forwarding database structures shared between the ICSSM host driver and PRU switch firmware. It models the FDB index table, MAC table, STP state bytes, flood enable flags, and host/PRU arbitration bytes.

## Important APIs/Data Structures
- `struct fdb_index_tbl_entry` maps a hash bucket to the first MAC-table entry and a bucket entry count.
- `struct fdb_index_array` contains `FDB_INDEX_TBL_MAX_ENTRIES` index entries.
- `struct fdb_mac_tbl_entry` stores a MAC address, age, zero-based port, and bit flags for static and active entries.
- `struct fdb_mac_tbl_array` contains `FDB_MAC_TBL_MAX_ENTRIES` MAC entries.
- `struct fdb_stp_config` stores one firmware STP state byte per port.
- `struct fdb_flood_config` stores bitfields controlling host, port1, and port2 flooding.
- `struct fdb_arbitration` contains `host_lock` and `pru_locks` for host/firmware mutual exclusion.
- `struct fdb_tbl` ties the shared-RAM `__iomem` regions together and tracks host-side `total_entries`.

## Control Flow
The header itself has no executable flow. `icssm_prueth_sw_fdb_tbl_init` assigns each pointer in `struct fdb_tbl` to fixed offsets in shared RAM, initializes flood and lock state, then FDB add/delete/purge paths use these pointers to update index and MAC arrays while holding the firmware arbitration lock.

## Dependencies
Includes Linux kernel/debugfs headers and local `icssm_prueth.h`. The array sizes and offsets are provided by `icssm_switch.h`, which must match the firmware memory map. The table uses `ETH_ALEN` and Linux `__iomem` annotations.

## Integration Points
Used by `icssm_prueth_switch.c` for all FDB memory updates and by `icssm_switchdev.c` for STP reads/writes. The fields are firmware-visible shared RAM, so users are the host driver and the PRU switch firmware rather than ordinary in-kernel consumers.

## Risks
The packed conceptual sizes in comments matter: C struct layout must remain compatible with firmware assumptions. Bitfield order in `struct fdb_mac_tbl_entry` and `struct fdb_flood_config` is compiler-ABI-sensitive, although the driver often reads/writes raw `flags` or bytes. Host `total_entries` is not stored in firmware memory, so it must stay synchronized with actual active table entries after insert/delete/purge. Incorrect `__iomem` access would be a correctness risk.

## Test/Build Signals
Build validation comes through switch support compilation. Runtime signals include correct FDB add/delete behavior, STP state propagation, flood enablement, and no PRU lock timeouts. Hardware bridge tests with static FDB entries, learned FDB entries, and purge-on-STP-change exercise this header's layout.
