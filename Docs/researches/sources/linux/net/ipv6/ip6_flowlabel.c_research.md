# Research: sources/linux/net/ipv6/ip6_flowlabel.c

## Purpose
`ip6_flowlabel.c` manages IPv6 flow labels allocated through socket options. It maintains a global hash table of labels, per-socket label lists, label ownership/share rules, expiration/linger handling, option merging, procfs visibility, and namespace cleanup.

## Important APIs/Data Structures
Global state includes `fl_ht[]`, `fl_size`, `ip6_fl_gc_timer`, `ip6_fl_lock`, and `ip6_sk_fl_lock`. `struct ip6_flowlabel` records label, destination, owner, share mode, options, refcount, timestamps, and namespace. Per-socket attachments use `struct ipv6_fl_socklist`.

Important functions include `__fl6_sock_lookup()`, `fl6_free_socklist()`, `fl6_merge_options()`, `ipv6_flowlabel_opt_get()`, `ipv6_flowlabel_opt()`, `ip6_flowlabel_init()`, and `ip6_flowlabel_cleanup()`.

## Control Flow
Flow-label lookup uses RCU over the hash table or per-socket list and increments the label `users` count if the object is still alive. `fl_create()` validates user requests, optional IPv6 transmit options, destination address, linger/expiry, and share ownership. `ipv6_flowlabel_get()` handles create-or-lookup semantics, duplicate checks, share compatibility, memory limits, label interning, and per-socket linking.

`ipv6_flowlabel_put()` removes a label from a socket list or disables TCP reflected flowlabel mode. `ipv6_flowlabel_renew()` extends linger/expiry for labels attached to the socket or, for privileged callers, global labels. `fl_release()` decrements users and schedules garbage collection, while `ip6_fl_gc()` removes expired unused labels. Namespace exit purges unused labels for that net namespace.

Procfs iteration under `CONFIG_PROC_FS` exposes current labels in `/proc/net/ip6_flowlabel` with owner, users, linger, expiry, destination, and option size.

## Dependencies
The file depends on socket option copy helpers, IPv6 datagram control parsing, raw/transport IPv6 option structures, capabilities, namespace and pid namespace helpers, RCU, timers, static keys, and optional procfs.

## Integration Points
IPv6 socket option handling calls `ipv6_flowlabel_opt()` and `ipv6_flowlabel_opt_get()`. Transmit option construction uses `fl6_merge_options()`. Socket teardown calls `fl6_free_socklist()`. The static key `ipv6_flowlabel_exclusive` signals when exclusive or option-bearing flow labels exist.

## Risks
Ownership/share checks enforce user-visible security semantics; loosening them can allow unintended label reuse. Refcount, RCU, and timer interactions are subtle because unused labels linger before final free. Flowlabel option parsing rejects trailing fragment options through `opt_flen`, and merging preserves non-fragment options from the label. Memory-limit logic has privileged exceptions and per-socket/global thresholds.

## Test/Build Signals
Build signals include IPv6 socket option support and optional procfs. Runtime signals include creating labels with explicit and random ids, duplicate/exclusive/share failures, renew and put actions, reflected TCP flowlabel mode, label expiration, namespace purge, and `/proc/net/ip6_flowlabel` output.
