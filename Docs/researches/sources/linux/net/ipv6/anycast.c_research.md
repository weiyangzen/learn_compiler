# Research: sources/linux/net/ipv6/anycast.c

## Purpose
`anycast.c` manages IPv6 anycast address membership for sockets and interfaces. It lets privileged sockets join or leave anycast groups, maintains per-device anycast address lists and routes, supports fast address lookup, emits rtnetlink notifications, and optionally exposes `/proc/net/anycast6`.

## Important APIs/data structures
Socket membership uses `struct ipv6_ac_socklist` hanging from `inet6_sk(sk)->ipv6_ac_list`. Device membership uses `struct ifacaddr6` entries on `inet6_dev->ac_list`, backed by `fib6_info` routes and refcounted with RCU freeing. A global `inet6_acaddr_lst` hash table plus `acaddr_hash_lock` accelerates net-wide lookups.

## Control flow
`ipv6_sock_ac_join()` checks `CAP_NET_ADMIN`, rejects multicast and duplicate local addresses, resolves or selects an interface, validates host/router prefix rules, then calls `__ipv6_dev_ac_inc()`. Device increment either bumps `aca_users` or allocates a route-backed `ifacaddr6`, publishes it under the device lock, inserts the route, joins solicited-node multicast, and notifies rtnetlink. Drop/close paths remove socket list entries and call decrement. `__ipv6_dev_ac_dec()` decrements users, unlinks the entry when zero, removes hash/route/solicited membership, notifies, and drops the RCU ref.

## Dependencies
The file depends on IPv6 address configuration, FIB route allocation and insertion, rtnetlink address notification helpers, netdevice lifetime helpers, procfs seq files, RCU, and per-device IPv6 state.

## Integration points
`ipv6_chk_acast_addr()` and `ipv6_chk_acast_addr_src()` are used by send/control paths and ICMP source selection to treat configured anycast addresses as valid. `ipv6_ac_destroy_dev()` is called during IPv6 device teardown. Procfs init/exit functions are per-net namespace hooks when `CONFIG_PROC_FS` is enabled.

## Risks
Membership changes span socket memory, device lists, a global hash, routes, and solicited-node multicast, so partial failure ordering matters. RCU readers depend on correct lock/refcount pairing. Host-mode prefix restrictions and router-mode interface selection affect whether unexpected anycast participation is permitted.

## Test/build signals
Build coverage depends on IPv6 core and optional procfs. Runtime signals include successful joins/leaves through socket options, `RTM_NEWANYCAST`/`RTM_DELANYCAST` notifications, correct route insertion/removal, `/proc/net/anycast6` output, and clean `ipv6_anycast_cleanup()` with empty global hash buckets.
