# Research: sources/linux/drivers/net/ethernet/chelsio/cxgb4/l2t.h

## Purpose
This header defines the cxgb4 Layer 2 Table interface, entry layout, state machine values, and skb callback storage for address-resolution failures.

## Important APIs/Data Structures
- `VLAN_NONE` and `L2T_SIZE` define VLAN sentinel and hardware table size.
- L2T states cover valid, stale, resolving, synchronous write, no-ARP, switching, and unused entries.
- `struct l2t_entry` stores state, index, IP/IPv6 address, ifindex, neighbor pointer, hash-chain links, pending skb queue, lock, refcount, VLAN, address family, logical port, and destination MAC.
- `arp_err_handler_t`, `struct l2t_skb_cb`, `L2T_SKB_CB()`, and `t4_set_arp_err_handler()` provide queued skb error callbacks.
- Public prototypes expose get/send/release/update, switching allocation, table initialization, write-reply handling, validity check, ntuple selection, and debugfs file operations.

## Control Flow
The header has one inline control path: `t4_set_arp_err_handler()` writes callback data into `skb->cb` before the skb is queued behind an unresolved L2T entry. The rest of the state machine is implemented in `l2t.c`.

## Dependencies
It includes spinlock, Ethernet, and atomic kernel headers and forward-declares adapter, neighbor, netdevice, file operation, and CPL reply types. It expects skbuff types to be visible in including translation units for callback helpers.

## Integration Points
Offload send paths obtain `l2t_entry` objects and call `cxgb4_l2t_send()`. Neighbor notifier code calls `t4_l2t_update()`. Firmware event handling calls `do_l2t_write_rpl()`. Debugfs registration uses `t4_l2t_fops`.

## Risks
`skb->cb` is shared scratch space; users of `t4_set_arp_err_handler()` must not conflict with other skb control block users before L2T consumes it. State constants are interpreted by `l2t.c`; changing order can affect comparisons such as entries below `L2T_STATE_SWITCHING` being hash-chain candidates.

## Test/Build Signals
Build signals include all L2T consumers compiling with the entry and callback definitions. Runtime signals include correct state transitions, callback invocation on ARP failure, and debugfs reporting matching entry fields.
