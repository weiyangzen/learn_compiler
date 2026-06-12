# Research: sources/linux/net/netlabel/netlabel_unlabeled.c

## Purpose
`netlabel_unlabeled.c` implements NetLabel support for unlabeled traffic. It maintains static fallback labels keyed by interface and source address, controls whether unmatched unlabeled packets are accepted, exposes generic netlink commands, and seeds the boot default.

## Important APIs/Data Structures
- `struct netlbl_unlhsh_tbl` is the interface hash table.
- `struct netlbl_unlhsh_iface` stores interface index, IPv4/IPv6 address lists, validity, and RCU linkage.
- `struct netlbl_unlhsh_addr4` and `addr6` associate an address/mask selector with an LSM secid.
- `netlbl_unlabel_genl_init()`, `netlbl_unlabel_init()`, `netlbl_unlhsh_add/remove()`, `netlbl_unlabel_getattr()`, and `netlbl_unlabel_defconf()` are the main exported/internal APIs.
- `netlabel_unlabel_acceptflg` controls fallback acceptance for unmatched unlabeled traffic.

## Control Flow
Initialization allocates the interface hash and registers a netdevice notifier. STATICADD/STATICADDDEF convert a security context to a secid, resolve an optional interface, create or find an interface bucket, add an address selector, audit, and increment protocol count. STATICREMOVE variants remove address selectors, delete empty interface entries, audit, and decrement protocol count. STATICLIST variants iterate hash/default entries with netlink callback skip counters. `netlbl_unlabel_getattr()` looks up the incoming interface, falls back to the default interface entry, then matches the packet source address; if no static match exists, it either returns `-ENOMSG` or accepts based on `netlabel_unlabel_acceptflg`.

## Dependencies
The file depends on RCU lists, spinlocks, netdevice lookup/notifiers, generic netlink, audit, security secctx/secid conversion, NetLabel address-list helpers, and management protocol accounting. IPv6 support is conditional.

## Integration Points
`netlabel_kapi.c` calls `netlbl_unlabel_getattr()` after labeled-protocol parsing fails and uses `netlbl_unlhsh_add/remove()` for kernel API configuration. `netlabel_user.c` registers the generic netlink family. `netlbl_unlabel_defconf()` is called during NetLabel boot initialization to allow unlabeled traffic and add the default unlabeled domain mapping.

## Risks
The file notes that it effectively uses `init_net` despite some namespace-safe parameters. Device-down handling removes interface entries asynchronously via RCU. Static label security context conversion can fail and must be audited correctly. The IPv4/IPv6 XOR checks in netlink handlers are subtle and must reject partial or mixed address pairs.

## Test/Build Signals
Test STATICADD/REMOVE/LIST and default variants for IPv4 and IPv6, interface-specific and default entries, netdevice down cleanup, security context conversion failure, accept flag toggling, and unmatched unlabeled packets with accept enabled and disabled.
