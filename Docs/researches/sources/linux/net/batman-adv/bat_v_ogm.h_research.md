# Research: sources/linux/net/batman-adv/bat_v_ogm.h

## Purpose
Declares the public interface of the B.A.T.M.A.N. V OGMv2 implementation so algorithm, interface, and packet dispatch code can initialize, drive, and receive OGM traffic.

## Important APIs/data structures
The header exports lifecycle functions `batadv_v_ogm_init()` and `batadv_v_ogm_free()`, per-hard-interface hooks `batadv_v_ogm_iface_enable()` and `batadv_v_ogm_iface_disable()`, delayed aggregation worker `batadv_v_ogm_aggr_work()`, primary address update hook `batadv_v_ogm_primary_iface_set()`, originator accessor `batadv_v_ogm_orig_get()`, and receive handler `batadv_v_ogm_packet_recv()`. It forward-relies on `struct batadv_priv`, `struct batadv_hard_iface`, `struct batadv_orig_node`, `struct sk_buff`, and `struct work_struct` from included headers.

## Control flow
The header does not implement control flow, but defines the call surface used by mesh initialization, hard-interface state transitions, workqueue dispatch, and packet receive demultiplexing. The expected sequence is initialize mesh OGM state, enable workers per hard interface, update primary originator address when the primary interface changes, process received OGM packets, disable interfaces, then free mesh-level state.

## Dependencies
Depends on `main.h` for batman-adv core types, Linux skb/workqueue/type definitions, and the implementation in `bat_v_ogm.c`.

## Integration points
Used by BATMAN_V algorithm registration code, hard-interface lifecycle code, receive path dispatch for `BATADV_OGM2`, and delayed work scheduling. The exported originator getter is also an integration seam for OGM-originated originator table creation.

## Risks
The prototypes expose ownership-sensitive objects: returned originator references must be released by callers, and skb receive ownership follows the implementation contract. Any mismatch between this header and algorithm hook setup will break BATMAN_V routing startup.

## Test/build signals
Build failures here indicate missing core batman-adv type declarations or mismatched implementation signatures. Runtime coverage should include calling all declared lifecycle hooks through normal mesh interface and hard-interface activation paths.
