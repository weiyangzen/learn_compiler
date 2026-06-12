# Research: sources/linux/net/ipv6/addrlabel.c

## Purpose
`addrlabel.c` implements the IPv6 address label policy table used by default source address selection. Labels follow RFC6724-style policy, with Linux-specific defaults and rtnetlink controls for adding, deleting, getting, and dumping address-label entries per network namespace.

The main consumer is source address selection in `addrconf.c`, where matching source and destination labels are preferred.

## Important APIs/Data Structures
Primary data structure:

- `struct ip6addrlbl_entry` stores a label policy entry: IPv6 `prefix`, `prefixlen`, optional `ifindex`, special `addrtype` restriction for mapped/compatible/loopback forms, `label`, hlist node, and RCU head.

Per-net state:

- `net->ipv6.ip6addrlbl_table.head` is the RCU-protected hlist of entries.
- `net->ipv6.ip6addrlbl_table.lock` protects mutations.
- `net->ipv6.ip6addrlbl_table.seq` increments on successful add/replace and is returned in netlink messages to let userspace notice table changes.

Important APIs:

- `ipv6_addr_label(struct net *net, const struct in6_addr *addr, int type, int ifindex)` returns the first matching label or `IPV6_ADDR_LABEL_DEFAULT` when no policy matches.
- `ipv6_addr_label_init()` / `ipv6_addr_label_cleanup()` register and unregister per-net namespace lifecycle for label tables.
- `ipv6_addr_label_rtnl_register()` registers rtnetlink handlers for `RTM_NEWADDRLABEL`, `RTM_DELADDRLABEL`, and `RTM_GETADDRLABEL`.

Internal helpers:

- `ip6addrlbl_init_table[]` contains the default policy table for `::/0`, `fc00::/7`, `fec0::/10`, `2002::/16`, `3ffe::/16`, `2001::/32`, `2001:10::/28`, `::ffff:0:0/96`, `::/96`, and `::1/128`.
- `__ip6addrlbl_match()` applies ifindex, address type, and prefix matching.
- `ip6addrlbl_alloc()` validates special address forms, normalizes the prefix, and allocates an entry.
- `__ip6addrlbl_add()` inserts entries in longest-prefix-priority order and optionally replaces existing entries.
- `ip6addrlbl_newdel()`, `ip6addrlbl_get()`, and `ip6addrlbl_dump()` implement netlink mutation, lookup, and dump operations.

## Control Flow
Namespace initialization in `ip6addrlbl_net_init()` initializes the lock and hlist, then adds every default policy entry through `ip6addrlbl_add()`. If any insertion fails, already inserted entries are removed with RCU freeing. Namespace exit in `ip6addrlbl_net_exit()` removes all entries under the table lock.

Lookup starts in `ipv6_addr_label()`. The caller supplies an address, type, and ifindex. The function masks the type down to special forms that labels care about, enters an RCU read section, walks the ordered hlist through `__ipv6_addr_label()`, and returns the matching label or `0xffffffff`.

Adding a label via netlink uses `ip6addrlbl_newdel()`. It parses `ifaddrlblmsg` and attributes, validates AF_INET6, prefix length, address, label, and ifindex existence for additions, rejects the reserved default label value, then calls `ip6addrlbl_add()` with `NLM_F_REPLACE` semantics. Deletion normalizes the prefix and removes the matching tuple.

Dumping validates strict dump requests, snapshots the label table sequence, walks the RCU hlist from the saved callback offset, and serializes each entry with `ip6addrlbl_fill()`. Getting a single label validates a `/128` request, checks optional ifindex existence, looks up the best policy for the supplied address, and unicasts a `RTM_NEWADDRLABEL` response.

## Dependencies
The file depends on IPv6 address helpers from `addrconf`/`ipv6` headers, especially `ipv6_addr_type()`, `ipv6_prefix_equal()`, `ipv6_addr_prefix()`, `ipv6_addr_equal()`, and exported constants such as `in6addr_any` and `in6addr_loopback`.

It uses rtnetlink and netlink attribute parsing/serialization, per-net subsystem registration, RCU hlist traversal, spin locks for mutations, `dev_get_by_index_rcu()` for ifindex validation, and `kfree_rcu()` for lockless readers.

## Integration Points
`addrconf.c` initializes this subsystem by calling `ipv6_addr_label_init()` from `addrconf_init()` and registers its rtnetlink handlers by calling `ipv6_addr_label_rtnl_register()`. It cleans the subsystem up through `ipv6_addr_label_cleanup()`.

Source address selection in `addrconf.c` calls `ipv6_addr_label()` for both destination and candidate source addresses. Rule 6 prefers a source address whose label matches the destination label.

Userspace tools such as `ip addrlabel` interact with this file through `RTM_NEWADDRLABEL`, `RTM_DELADDRLABEL`, and `RTM_GETADDRLABEL` messages.

## Risks
Ordering of the hlist is part of lookup semantics. A shorter prefix placed before a longer prefix would change source address selection results. Replacement must preserve ordering and update the sequence counter.

RCU and mutation locking must remain paired correctly. Readers walk without taking the spin lock, so deletion and replacement must use RCU-safe list operations and deferred freeing.

Validation of mapped, compatible, and loopback prefixes prevents impossible or ambiguous special-type matches. Relaxing those checks can make policies match addresses they were not intended to cover.

The default label value `0xffffffff` has sentinel meaning for "no policy"; allowing userspace to install it would make a real policy indistinguishable from a miss.

Ifindex-specific labels depend on current device existence at add/get time, but table entries are not automatically described here as tied to device lifetime. Tests should consider namespace and device deletion interactions.

## Test/Build Signals
Build signals include successful registration from `addrconf_init()` and availability of rtnetlink handlers for address labels.

Runtime checks should verify that a new namespace starts with the default policy table, that `ip addrlabel list` returns entries in longest-prefix-priority order, that add/replace/delete changes the table sequence and lookup results, and that invalid requests are rejected: non-AF_INET6, prefix length above 128, missing address or label, reserved label `0xffffffff`, invalid ifindex, and unsupported strict-get attributes.

Source selection tests should demonstrate that destination labels affect candidate source preference when all earlier RFC6724 rules are equal.

