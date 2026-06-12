# Research: sources/linux/net/netlabel/netlabel_kapi.c

## Purpose
`netlabel_kapi.c` provides the kernel-facing NetLabel API used by LSMs and protocol engines. It bridges configuration, domain mapping lookup, socket/request/sk_buff labeling, category map helpers, bitmap helpers, cache management, auditing, and subsystem initialization.

## Important APIs/Data Structures
- Configuration APIs: `netlbl_cfg_map_del()`, `netlbl_cfg_unlbl_map_add()`, static unlabeled add/delete, CIPSOv4 DOI/map add/delete, and CALIPSO DOI/map add/delete.
- Category map helpers: `netlbl_catmap_walk()`, `walkrng()`, `getlong()`, `setbit()`, `setrng()`, and `setlong()`.
- Bitmap helpers: `netlbl_bitmap_walk()` and `netlbl_bitmap_setbit()`.
- LSM APIs: `netlbl_enabled()`, `netlbl_sock_setattr/delattr/getattr()`, `netlbl_conn_setattr()`, `netlbl_req_setattr/delattr()`, `netlbl_skbuff_setattr/getattr/err()`, and cache helpers.
- `netlbl_init()` is the `subsys_initcall` bootstrap.

## Control Flow
Configuration functions allocate domain-map objects, acquire DOI references when needed, and hand ownership to `netlbl_domhsh_add()` or cleanup on failure. Runtime labeling functions perform RCU-protected domain lookups by domain/family or by destination address, then dispatch to CIPSOv4, CALIPSO, or unlabeled behavior. Packet get-attribute first checks labeled protocols and then falls back to static/unlabeled lookup. Initialization creates the domain hash, initializes unlabeled static-label storage, registers generic netlink families, and installs the default unlabeled configuration.

## Dependencies
The file depends on NetLabel domain hash, unlabeled support, CIPSOv4, CALIPSO, audit helpers, IP/IPv6 headers, and exported NetLabel types in `<net/netlabel.h>`. CALIPSO paths are compiled conditionally on IPv6.

## Integration Points
LSMs call these APIs to apply or read labels on sockets and packets. Protocol engines call `netlbl_audit_start()`. User-space configuration indirectly reaches many of these helpers through generic netlink management code.

## Risks
Mapping lookup results are used under RCU; callers and helper functions must not retain them after unlock. Socket-label operations require exclusive socket access or correct lock checks. Unlabeled mappings intentionally delete supported labels when a destination resolves to unlabeled, which can surprise callers expecting only additive behavior. Protocol count drives `netlbl_enabled()`, so add/remove accounting must remain balanced.

## Test/Build Signals
Builds should cover IPv6 enabled and disabled. Runtime tests should cover domain default fallback, address-selector maps, unlabeled static fallback, socket/request/sk_buff set and get paths, category bitmap edge offsets, and `netlbl_enabled()` transitions after adding/removing protocols.
