# Research: sources/linux/drivers/net/ethernet/chelsio/cxgb3/l2t.h

## Purpose

This header defines the Chelsio T3 Layer-2 Table (L2T) data model and API. L2T maps Linux neighbour entries and VLAN/interface metadata to hardware L2 table entries used by offloaded connections and queued packets waiting for address resolution.

## Important APIs and Data Structures

- `enum { L2T_STATE_VALID, L2T_STATE_STALE, L2T_STATE_RESOLVING, L2T_STATE_UNUSED }` defines the per-entry resolution lifecycle.
- `struct l2t_entry` stores hardware index, destination IPv4 address, output ifindex, SMT index, VLAN TCI, neighbour pointer, hash-chain links, ARP-resolution skb queue, lock, reference count, and cached destination MAC.
- `struct l2t_data` owns the flexible array of L2T entries, allocation rover, free-entry count, table lock, and RCU cleanup hook.
- `struct l2t_skb_cb` overlays `skb->cb` with an optional ARP failure callback.
- `set_arp_failure_handler()` stores an address-resolution failure hook on an skb.
- `L2DATA(cdev)` reads `t3cdev->l2opt` under RCU.
- `t3_l2t_get()`, `t3_l2t_update()`, `t3_l2t_send_slow()`, `t3_l2e_free()`, and `t3_init_l2t()` are implemented in `l2t.c`.
- `l2t_send()` is the fast-path helper: valid entries send immediately through `cxgb3_ofld_send()`, while other states fall back to `t3_l2t_send_slow()`.
- `l2t_release()` and `l2t_hold()` manipulate reference counts and free-entry accounting.

## Control Flow

Callers obtain an entry with `t3_l2t_get()`, hold it while programming or using an offloaded connection, and send packets with `l2t_send()`. Valid entries go straight to the offload send path. Resolving or stale entries enter the slower implementation, where packets may be queued until Linux neighbour resolution updates the entry. `l2t_release()` decrements the reference count and returns an entry to the free pool when the last user drops it.

## Dependencies

The header depends on Linux spinlocks, atomics, skbuffs, RCU, and neighbour/dst networking types. It includes local `t3cdev.h` and declares `cxgb3_ofld_send()` from the offload layer, making it a bridge between Linux neighbour state and Chelsio offload transmission.

## Integration Points

- `cxgb3_offload.c` installs `t3_l2t_update()` as the offload device neighbour-update method and uses L2T entries during route redirect handling.
- `l2t.c` implements hardware L2 table writes using CPL work requests and firmware opcodes from `firmware_exports.h`.
- Upper-layer offload clients use `l2t_entry` pointers for connection setup and redirect callbacks.
- `cxgb3_offload_deactivate()` drops `t3cdev->l2opt` and frees `struct l2t_data` through RCU.

## Risks

- `skb->cb` overlaying requires callers not to conflict with other skb control block users.
- `l2t_release()` assumes RCU access to `t3cdev->l2opt`; release during or after offload teardown must not race past the RCU grace period.
- Entry state transitions rely on table and per-entry locks; missing lock discipline can corrupt hash chains or queue packets behind the wrong neighbour.
- The table hash masks with `nentries - 1`, so capacities should be powers of two.

## Test and Build Signals

Build coverage comes from compiling `l2t.c` and offload users. Runtime signals include successful ARP resolution for offloaded connections, L2T write replies with no error status, route redirect handling that updates TCB L2T indices, and lockdep/RCU runs with neighbour updates and offload teardown under traffic.
