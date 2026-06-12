# Research: sources/linux/drivers/net/ethernet/microchip/sparx5/sparx5_mactable.c

## Purpose

`sparx5_mactable.c` implements Sparx5 MAC address table control. It provides the hardware operations for learning, looking up, iterating, and forgetting MAC/VLAN entries, plus a software mirror of bridge-visible FDB entries. It also initializes MAC-table ageing, flushes the hardware table at driver startup, installs a CPU broadcast entry, and runs a delayed work loop that periodically scans hardware-learned entries and reports add/delete/move events to switchdev.

## Important APIs and Data Structures

- `struct sparx5_mact_entry` is the file-local software FDB cache. It stores a list node, MAC address, VLAN ID, destination port, and state flags: `MAC_ENT_ALIVE`, `MAC_ENT_MOVED`, and `MAC_ENT_LOCK`.
- Hardware command constants define the values written to `LRN_COMMON_ACCESS_CTRL`: learn, unlearn, lookup, read, write, scan, find-smallest, and clear-all.
- Hardware destination type constants define how `LRN_MAC_ACCESS_CFG_2` encodes an entry target: physical port/UPSID, CPU/internal, global aggregation, or multicast PGID index.
- Public MAC-table APIs exported through `sparx5_main.h` are `sparx5_mact_learn()`, `sparx5_mact_getnext()`, `sparx5_mact_find()`, `sparx5_mact_forget()`, `sparx5_add_mact_entry()`, `sparx5_del_mact_entry()`, `sparx5_mc_sync()`, `sparx5_mc_unsync()`, `sparx5_set_ageing()`, `sparx5_mact_init()`, and `sparx5_mact_deinit()`.
- Internal helpers include `sparx5_mact_select()` for programming the MAC/VLAN selector registers, `sparx5_mact_wait_for_completion()` for polling the hardware shot bit, `sparx5_mact_get()` for decoding a selected/returned entry, and software-cache helpers for allocation and lookup.

## Control Flow

The basic hardware operation pattern is consistent across learn, lookup, iteration, and forget:

1. Take `sparx5->lock`, which is documented in `sparx5_main.h` as the MAC register lock.
2. Call `sparx5_mact_select()` to pack VID and MAC into `LRN_MAC_ACCESS_CFG_0` and `LRN_MAC_ACCESS_CFG_1`.
3. For learn operations, populate `LRN_MAC_ACCESS_CFG_2` with destination address/type, valid bit, and locked bit.
4. Write a command plus `MAC_TABLE_ACCESS_SHOT` to `LRN_COMMON_ACCESS_CTRL`.
5. Poll until the shot bit clears with `readx_poll_timeout()`.
6. Decode result registers for lookup/get-next paths, then release the lock.

`sparx5_add_mact_entry()` handles externally added bridge FDB entries. It first checks whether hardware already has the entry. If not, it ensures the software table contains a matching `sparx5_mact_entry`, learns the entry into hardware, marks a new entry as locked, and notifies switchdev with `SWITCHDEV_FDB_ADD_TO_BRIDGE`.

`sparx5_del_mact_entry()` walks the software table under `mact_lock`, removes matching MAC entries for a specific VID or all VIDs when `vid == 0`, calls hardware unlearn for each removed VID, and frees the cached entry.

`sparx5_mact_pull_work()` is the periodic synchronization loop. It clears transient flags on all cached entries, scans hardware from MAC zero/VID zero using `MAC_CMD_FIND_SMALLEST`, handles each valid entry with `sparx5_mact_handle_entry()`, then removes and notifies entries that were neither seen in hardware nor locked. It requeues itself after `SPX5_MACT_PULL_DELAY`.

`sparx5_mact_init()` initializes the MAC register mutex, flushes the hardware MAC table, sets default bridge ageing, learns the host broadcast entry to the CPU PGID, initializes MDB and MACT list state, creates the MACT workqueue, and starts the delayed pull worker.

## Dependencies

- Uses Linux bridge and switchdev interfaces: `BR_DEFAULT_AGEING_TIME`, `SWITCHDEV_FDB_ADD_TO_BRIDGE`, `SWITCHDEV_FDB_DEL_TO_BRIDGE`, `switchdev_notifier_fdb_info`, and `call_switchdev_notifiers()`.
- Uses kernel list, mutex, device-managed allocation, workqueue, Ethernet address, and polling primitives.
- Uses Sparx5 register accessor helpers from `sparx5_main.h`: `spx5_rd()`, `spx5_wr()`, and `spx5_rmw()`.
- Uses register field macros from `sparx5_main_regs.h`, especially `LRN_*` fields.
- Relies on shared driver state in `struct sparx5`: `lock`, `mact_lock`, `mact_entries`, `mdb_lock`, `mdb_entries`, `mact_work`, `mact_queue`, `bridge_mask`, `ports`, `dev`, and target constants under `sparx5->data->consts`.
- Uses PGID helpers declared in `sparx5_main.h`, especially `sparx5_get_pgid()` and the `PGID_CPU` constant.

## Integration Points

- `sparx5_main.c` calls `sparx5_mact_init()` during probe after VCAP initialization and before stats, frame I/O, PTP, netdev registration, and notifier registration. On failure it unwinds through `sparx5_mact_deinit()`.
- `sparx5_main.c` calls `sparx5_mact_deinit()` during remove and probe cleanup.
- Switchdev bridge integration enters through `sparx5_add_mact_entry()` and `sparx5_del_mact_entry()` and receives asynchronous notifications from `sparx5_mact_pull_work()`.
- Multicast netdev address synchronization enters through `sparx5_mc_sync()` and `sparx5_mc_unsync()`, mapping multicast addresses to or from the CPU PGID on the port PVID.
- VLAN and forwarding state affect filtering: hardware-learned entries are ignored unless their destination type is physical UPSID/port, their port is in range, and the port bit is set in `sparx5->bridge_mask`.

## Risks

- `sparx5_del_mact_entry()` holds `mact_lock` while calling `sparx5_mact_forget()`, which takes `sparx5->lock`. Other paths generally take `sparx5->lock` and may later take `mact_lock` only indirectly; lock-order changes elsewhere could create deadlock risk.
- `sparx5_mact_handle_entry()` reads `mact_entry->flags` after releasing `mact_lock` in the `found` path. The current local flow avoids freeing that entry before the check, but concurrent delete activity would make this a sensitive lifetime area.
- `devm_kzalloc(..., GFP_ATOMIC)` is used for software MACT entries because allocation may happen from paths that should not sleep. Allocation failure silently drops a hardware-learned entry in the pull worker.
- Hardware access failures in the periodic scan end the current scan and the worker still requeues, so persistent polling timeouts may produce stale bridge state until a later successful scan.
- `sparx5_mact_init()` initializes `sparx5->lock`, which is also a broad MAC register lock in `struct sparx5`; any earlier user of the same lock before MACT init would be invalid.

## Test and Build Signals

- Compile-time coverage should include `CONFIG_NET_SWITCHDEV`, bridge support, and generated Sparx5 register macros because this file directly depends on switchdev notifiers and `LRN_*` fields.
- Useful runtime signals are absence of `MAC flush error` during `sparx5_mact_init()` and absence of repeated poll timeouts from MAC table commands.
- Bridge FDB behavior can be validated by adding/deleting static FDB entries, observing that hardware learn/forget succeeds, and confirming switchdev add/delete notifications are emitted exactly once for software-tracked entries.
- Dynamic learning can be validated by bridging Sparx5 ports, sending traffic with new source MACs, and confirming the delayed worker reports learned entries and later removes aged entries after hardware ageing.
- Multicast synchronization can be exercised by joining and leaving multicast addresses on a port and checking that entries are learned to and removed from the CPU PGID for the port PVID.
