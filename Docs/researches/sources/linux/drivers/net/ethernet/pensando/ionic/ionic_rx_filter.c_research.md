# Research: sources/linux/drivers/net/ethernet/pensando/ionic/ionic_rx_filter.c

## Purpose
- Implements the Pensando Ionic receive-filter cache and firmware synchronization path for MAC, VLAN, MAC/VLAN, and packet-class steering filters.
- Maintains software copies of firmware RX filter add commands so filters can be replayed after device reset and synchronized after netdev address/VLAN list changes.

## Important APIs/Data Structures
- `ionic_rx_filter_save()` records a firmware add completion into `struct ionic_rx_filter`, keyed both by hash material and by firmware `filter_id`.
- Lookup helpers include `ionic_rx_filter_by_vlan()`, `ionic_rx_filter_by_addr()`, and `ionic_rx_filter_rxsteer()`.
- Lifecycle helpers are `ionic_rx_filters_init()`, `ionic_rx_filters_deinit()`, `ionic_rx_filter_free()`, and `ionic_rx_filter_replay()`.
- Public operations include `ionic_lif_list_addr()`, `ionic_lif_addr_add()`, `ionic_lif_addr_del()`, `ionic_lif_vlan_add()`, `ionic_lif_vlan_del()`, and `ionic_rx_filter_sync()`.
- Internal state uses `IONIC_FILTER_STATE_NEW`, `IONIC_FILTER_STATE_SYNCED`, and `IONIC_FILTER_STATE_OLD` to defer adds/deletes safely.

## Control Flow
- Initialization creates the hash and id hlist heads under `lif->rx_filters.lock`.
- Add/list operations build `IONIC_CMD_RX_FILTER_ADD` requests, save pending software entries, and set `IONIC_LIF_F_FILTER_SYNC_NEEDED` when work must be retried by sync.
- `ionic_lif_filter_add()` premarks or creates a software entry, checks local capacity counters, posts the adminq command when appropriate, updates VLAN/unicast/multicast counters, and refreshes the stored firmware id.
- `ionic_lif_filter_del()` finds the stored filter, removes it from software, decrements counters, and posts `IONIC_CMD_RX_FILTER_DEL` unless the entry was never sent to firmware.
- `ionic_rx_filter_sync()` copies NEW/OLD entries to temporary lists while locked, then processes deletes before adds so overflow conditions can clear before new filters are attempted.
- `ionic_rx_filter_replay()` reposts saved add commands after reset, drops entries that cannot be replayed, and rebuilds the id hash with new firmware ids.

## Dependencies
- Uses Linux hlist/list/spinlock primitives and atomic GFP allocation through `devm_kzalloc()`.
- Depends on Ionic core structures from `ionic.h`, `ionic_lif.h`, and `ionic_rx_filter.h`.
- Relies on admin queue helpers such as `ionic_adminq_post_wait()`, `ionic_adminq_post_wait_nomsg()`, and error printing helpers.
- Uses firmware command layouts and constants from the Ionic interface headers, especially `struct ionic_rx_filter_add_cmd`.

## Integration Points
- Called by LIF address and VLAN management paths to keep firmware filters aligned with netdev state.
- Feeds reset recovery by replaying stored filter add commands after firmware context recreation.
- Uses `lif->nvlans`, `lif->nucast`, `lif->nmcast`, `lif->max_vlans`, and identity filter limits to coordinate with wider LIF resource accounting.
- Filter sync is triggered through `IONIC_LIF_F_FILTER_SYNC_NEEDED`, which allows asynchronous retry after transient adminq failures.

## Risks
- `*(u32 *)addr` is used as the MAC hash key; this assumes acceptable unaligned access behavior on the target build and only keys on the first four bytes before full `memcmp()`.
- The MAC/VLAN match case is saved but not implemented in `ionic_rx_filter_find()`, so only specific paths can manage it safely.
- Recoverable adminq errors intentionally suppress hard failure, which can leave filters pending until a later sync.
- Counter updates around add/delete must remain paired with state transitions; mistakes can create false ENOSPC decisions.

## Test/Build Signals
- Build coverage requires this file to compile with the Ionic driver and firmware command definitions.
- Runtime signals include successful MAC/VLAN add and delete operations, stable multicast/unicast counters, and absence of replay failure messages after reset.
- Useful tests include netdev address-list changes, VLAN add/remove loops, adminq timeout/retry fault injection, and reset recovery with filters present.
