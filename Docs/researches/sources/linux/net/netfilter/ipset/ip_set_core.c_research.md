# Research: sources/linux/net/netfilter/ipset/ip_set_core.c

## Purpose
`ip_set_core.c` implements the core IP set subsystem: set type registration, per-network set storage, netlink command handling, userspace compatibility sockopts, kernel-side add/delete/test APIs, extension management, references, and module initialization.

## Important APIs/Data Structures
- `ip_set_type_list` stores registered set type modules under `ip_set_type_mutex`.
- `struct ip_set_net` holds the per-net `ip_set_list`, maximum set count, and teardown flags.
- Exported helpers include `ip_set_type_register`, `ip_set_type_unregister`, `ip_set_alloc`, `ip_set_free`, address parsers, `ip_set_elem_len`, `ip_set_get_extensions`, `ip_set_put_extensions`, `ip_set_match_extensions`, `ip_set_test`, `ip_set_add`, `ip_set_del`, and set lookup/reference helpers.
- Extension metadata lives in `ip_set_extensions[]` for counters, timeout, skbinfo, and comments.
- `ip_set_netlink_subsys` registers nfnetlink callbacks for create, destroy, flush, rename, swap, list/save, add, del, test, header, type, protocol, and index/name lookup.

## Control Flow
Type modules register an `ip_set_type`, and create requests locate/autoload the type, allocate a base `struct ip_set`, parse type-specific attributes, call the type create method, and insert the set into the per-net array. Kernel packet paths call `ip_set_test/add/del`, which validate dimension/family and dispatch to the variant's `kadt`. Userspace add/delete/test requests parse netlink attributes and call variant `uadt`, retrying after resize when a hash type returns `-EAGAIN` or `-ERANGE`. Destroy and flush cancel GC and invoke variant cleanup; dump/list holds netlink references and delegates headers/elements to the variant.

## Dependencies
The core depends on Netfilter, Xtables parameters, nfnetlink, generic net namespaces, RCU, spinlocks, module loading, netlink attribute parsing, and ipset public headers. It also registers a legacy `SO_IP_SET` sockopt interface for iptables/ip6tables lookups.

## Integration Points
Concrete set modules plug in through `ip_set_type_register()` and variant callbacks. Xtables `set` match/`SET` target and other kernel users call exported lookup and ADT APIs. Userspace `ipset(8)` communicates through `NFNL_SUBSYS_IPSET`. Per-net initialization ties set lifetime to network namespace lifetime.

## Risks
Reference accounting is split between external refs and netlink dump refs, and swap/rename/destroy depend on correct locking with `ip_set_ref_lock`. Extension offsets and destructors must stay consistent with element layout from each type. Netlink batch error reporting mutates returned line numbers. Resizable hash variants release nfnetlink during retry windows while holding temporary references, so teardown races are a key concern.

## Test/Build Signals
Build with `CONFIG_IP_SET` plus several set types. Runtime signals include protocol/type discovery, create/destroy/flush/rename/swap, add/delete/test via netlink and packet path, dump/save with large sets, namespace teardown, legacy sockopt lookups, module autoload, and lockdep/RCU checks during concurrent dump, resize, and destroy.
