# Research: sources/linux/drivers/net/ethernet/chelsio/cxgb4/l2t.c

## Purpose
This file manages the cxgb4 Layer 2 Table shadow state. It maps neighbors or switching destinations to hardware L2T entries, writes MAC/VLAN/port information to hardware, queues offload packets while address resolution is pending, and exposes debugfs display support.

## Important APIs/Data Structures
- `struct l2t_data` owns the L2T range, lock, free count, rover pointer, and flexible array of `l2t_entry`.
- `cxgb4_l2t_get()` finds or allocates a neighbor-backed L2T entry.
- `cxgb4_l2t_send()` sends or queues packets depending on entry state.
- `t4_l2t_update()` reacts to kernel neighbor updates.
- `t4_l2t_alloc_switching()` allocates non-hashed switching entries for filter/switching rules.
- `cxgb4_l2t_release()` drops references and frees entries when refcount reaches zero.
- `do_l2t_write_rpl()` handles firmware write replies.
- `t4_l2t_fops` exposes a seq_file view of the table.

## Control Flow
Neighbor lookup hashes IPv4 entries into the first half and IPv6 into the second half of the table. Existing entries are refcounted and refreshed from the neighbor; otherwise a free entry is removed from any old hash chain, initialized as resolving, linked into the bucket, and returned.

Sending uses valid/stale entries immediately, while resolving or sync-write entries queue skbs on `arpq` and may trigger neighbor resolution and a synchronous hardware write. Neighbor updates either write a resolved entry to hardware, mark entries stale/valid, or drain queued packets through registered ARP error callbacks on failure. Switching entries bypass hash chains and are written immediately.

## Dependencies
The file depends on skb, netdevice, VLAN, jhash, debugfs, seq_file, and neighbour APIs. Driver dependencies include `cxgb4.h`, `l2t.h`, `t4_msg.h`, `t4fw_api.h`, `t4_regs.h`, and `t4_values.h`.

## Integration Points
ULD and offload transmit paths use L2T entries to select MAC/VLAN/port information. Firmware CPL reply handling calls `do_l2t_write_rpl()`. Debugfs uses `t4_l2t_fops`. Filter/switching code can allocate switching L2T entries.

## Risks
Correctness depends on lock ordering between table rwlock, entry spinlocks, and neighbor references. Queued skb failure handling uses skb control block storage, so callers must set handlers before queueing if they need custom errors. `do_l2t_write_rpl()` assumes reply TIDs map into this adapter's L2T range. Switching entries are not visible to neighbor updates and require explicit release.

## Test/Build Signals
Signals include successful IPv4/IPv6 neighbor entry allocation, queued packets draining after ARP/ND resolution, failure callbacks on unresolved neighbors, debugfs table output, switching entry allocation/reuse, and balanced `nfree`/refcount behavior under reuse.
