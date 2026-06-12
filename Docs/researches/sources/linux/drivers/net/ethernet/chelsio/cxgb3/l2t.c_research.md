# Research: sources/linux/drivers/net/ethernet/chelsio/cxgb3/l2t.c

## Purpose

This file implements the Chelsio T3 L2 table manager. It allocates and reuses hardware L2T entries, tracks Linux neighbour state, queues offload packets while ARP/ND resolution is pending, writes resolved MAC/VLAN/interface data to hardware, and flushes queued packets once an entry becomes usable.

## Important APIs and Data Structures

- `t3_init_l2t()` allocates `struct l2t_data` with a flexible `l2tab[]`, initializes locks, states, queues, indices, and free-count accounting.
- `t3_l2t_get()` looks up or allocates an L2T entry for a destination/route/device tuple and attaches a neighbour reference.
- `t3_l2t_send_slow()` handles non-valid entries by revalidating stale neighbours, queueing packets during resolution, allocating a CPL write skb, and retrying after neighbour resolution.
- `t3_l2t_update()` reacts to Linux neighbour changes, updates cached MAC/state, issues hardware writes, and handles queued packets on failure.
- `t3_l2e_free()` releases neighbour references and returns an entry to the free pool when its reference count reaches zero.
- Internal helpers include `arp_hash()`, `neigh_replace()`, `setup_l2e_send_pending()`, `alloc_l2e()`, `reuse_entry()`, and `handle_failed_resolution()`.
- `VLAN_NONE` is the sentinel VLAN TCI for non-VLAN neighbours.

## Control Flow

Initialization starts in `t3_init_l2t()`, normally from offload activation. On connection setup or route redirect, `t3_l2t_get()` resolves the Linux neighbour with `dst_neigh_lookup()`, hashes by IPv4 address and ifindex, and searches the L2T chain. A hit increments the reference count and, if revived from zero, calls `reuse_entry()` to refresh neighbour/state. A miss allocates a free entry, inserts it into the hash bucket, marks it resolving, stores neighbour/VLAN/SMT metadata, and returns it to the caller.

Sending goes through `l2t_send()` in the header. Valid entries go directly to `cxgb3_ofld_send()`. Stale entries kick neighbour revalidation and then send. Resolving entries enqueue the skb, trigger neighbour resolution, and when possible issue `setup_l2e_send_pending()` to write a `CPL_L2T_WRITE_REQ` followed by all queued packets. `t3_l2t_update()` is called from netevent neighbour updates; it finds matching entries, changes state based on `nud_state`, sends hardware writes on success or MAC changes, and drains failed queues through optional skb failure handlers.

## Dependencies

This file depends on Linux skb queues, netdevice/VLAN helpers, Jenkins hash, neighbour APIs, RCU, atomics, and locks. Local dependencies include `common.h`, `t3cdev.h`, `cxgb3_defs.h`, `l2t.h`, `t3_cpl.h`, and `firmware_exports.h`. It sends CPL work requests through `cxgb3_ofld_send()` and uses port information from `netdev_priv()`.

## Integration Points

- `cxgb3_offload_activate()` allocates the L2T and stores it in `t3cdev->l2opt`; `cxgb3_offload_deactivate()` clears and frees it through RCU.
- `cxgb3_offload.c` invokes `t3_l2t_update()` from the netevent notifier and uses `t3_l2t_get()` in redirect processing.
- Offload clients hold `struct l2t_entry` references while connections depend on a hardware L2 table index.
- Firmware receives `CPL_L2T_WRITE_REQ` messages using `FW_WROPCODE_FORWARD`, with VLAN, priority, SMT index, L2T index, and destination MAC derived here.

## Risks

- `t3_l2t_update()` assumes `L2DATA(dev)` is available; callers must not deliver neighbour updates after offload data has been torn down except under RCU-safe conditions.
- `arp_hash()` masks by `nentries - 1`; non-power-of-two capacities reduce hash correctness.
- Allocation starts at entry 1 and treats entry 0 as unused, so capacity and free-count calculations must preserve that reserved slot.
- On transient skb allocation failure in the resolving path, packets remain queued and rely on later traffic or neighbour updates to retry.
- Entry reuse has several races with refcount-zero entries; table and entry lock ordering must remain table lock outside entry lock.
- `handle_failed_resolution()` may send packets even without a failure handler, a behavior the source comment itself questions.

## Test and Build Signals

Build signals include exported symbols `t3_l2t_send_slow`, `t3_l2e_free`, and `t3_l2t_get` resolving for offload users. Runtime signals include successful offloaded connection setup after ARP resolution, no error `CPL_L2T_WRITE_RPL` replies, correct VLAN-tagged offload routing, redirect tests updating TCB L2T indices, and teardown under active neighbour churn without RCU or lockdep warnings.
