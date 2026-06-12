# Research: sources/linux/net/batman-adv/translation-table.h

## Purpose

`translation-table.h` declares the public TT interface for batman-adv. It lets other subsystems initialize and tear down TT state, learn and remove local clients, query global clients, resolve Ethernet destinations to originators, dump TT state to netlink, and check isolation or roaming state.

## Important APIs/data structures

The header exposes lifecycle functions (`batadv_tt_init()`, `batadv_tt_free()`, cache init/destroy), local table operations (`batadv_tt_local_add()`, `batadv_tt_local_remove()`, `batadv_tt_local_commit_changes()`, `batadv_tt_local_resize_to_mtu()`), global table operations (`batadv_tt_global_hash_find()`, `batadv_tt_global_hash_count()`, `batadv_tt_global_del_orig()`, `batadv_tt_add_temporary_global_entry()`), lookup helpers (`batadv_transtable_search()`, `batadv_is_my_client()`), isolation and roaming helpers, and netlink dump functions.

It also provides the inline `batadv_tt_global_entry_put()` wrapper, which releases `struct batadv_tt_global_entry` references using `batadv_tt_global_entry_release()`. Exposed types include `struct batadv_priv`, `struct batadv_orig_node`, `struct batadv_tt_global_entry`, `struct net_device`, `struct sk_buff`, `struct netlink_callback`, and `struct kref`.

## Control flow

Mesh setup initializes TT tables with `batadv_tt_init()`, while module-level setup uses `batadv_tt_cache_init()`. Packet ingress and bridge learning paths add or remove local clients. Transmit paths call `batadv_transtable_search()` to map a destination MAC/VLAN to an originator. Routing paths query roaming and local ownership to reroute or deliver packets. Netlink handlers call the dump functions. Teardown calls `batadv_tt_free()` and module unload calls `batadv_tt_cache_destroy()`.

## Dependencies

The header depends on `main.h`, kernel kref, netdevice, netlink, skb, and type headers. The implementation depends on `translation-table.c` and interoperates with routing, send, TVLV, netlink, originator, and mesh-interface code.

## Integration points

This is the main contract between TT internals and the rest of batman-adv. `send.h` users rely on TT lookup for client unicast. `routing.c` relies on local/global roaming queries and global deletion by originator. Netlink code relies on dump functions. Lifecycle code relies on init/free and cache management.

## Risks

Returned global TT entries are reference counted and must be released with `batadv_tt_global_entry_put()`. `batadv_transtable_search()` returns a referenced originator, so callers must release it through the originator API. Several APIs take mutable `u8 *` address pointers even when they conceptually only read addresses, which can obscure const-correctness. VLAN identifiers must be passed consistently or lookups and isolation checks will silently miss entries.

## Test/build signals

Compile signals include all consumers matching the exported signatures and the inline put helper linking to `batadv_tt_global_entry_release()`. Behavioral signals include successful client lookup from send paths, route deletion cleanup, local/global netlink dumps, roaming checks, AP isolation checks, and full TT cleanup during mesh teardown.
