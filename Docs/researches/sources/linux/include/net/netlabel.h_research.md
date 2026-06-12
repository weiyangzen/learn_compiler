# Research: sources/linux/include/net/netlabel.h

## Purpose
Defines the NetLabel interface between LSMs, CIPSO/CALIPSO/unlabeled configuration, socket/sk_buff labeling, category maps, label caches, and audit reporting.

## Important APIs/Data Structures
Key structures include `netlbl_audit`, `netlbl_lsm_cache`, `netlbl_lsm_catmap`, `netlbl_lsm_secattr`, and `netlbl_calipso_ops`. Constants define protocol version, netlink subsystem IDs/names, category-map sizing, and secattr flag bits. APIs allocate/free secattr caches and category maps, initialize/destroy/free security attributes, add/delete domain and static mappings, add/delete/map CIPSOv4 and CALIPSO DOIs, walk/set category maps and bitmaps, set/get/delete labels on sockets, requests, connections, and sk_buffs, report sk_buff errors, check socket lock state, invalidate/add cache entries, start audits, and access registered CALIPSO ops. When NetLabel is disabled, stubs return `-ENOSYS`, zero, NULL, or no-op values.

## Control Flow
Configuration flow installs domain-to-label mappings and DOI definitions. Runtime flow initializes an LSM secattr, sets it on sockets/requests/sk_buffs or extracts it from incoming packets, optionally caches derived attributes, and emits audit records for configuration or packet-label events. Category maps represent MLS categories as linked bitmaps that can be walked or extended.

## Dependencies
Depends on audit buffers, sockets, request sockets, sk_buffs, IPv4/IPv6 address types, CIPSO and CALIPSO DOI objects, GFP allocation, RCU cache freeing, and `CONFIG_NETLABEL` conditionals.

## Integration Points
Integrates LSM security attributes with network packet labeling protocols and netlink management. Socket and skb helpers are the touchpoints for protocol stacks and security modules.

## Risks
Secattr flags encode ownership and cacheability; freeing domain strings, cache objects, or category maps incorrectly can leak or double-free. Category map operations must allocate as ranges grow. Disabled stubs can make labeling silently unavailable to callers that do not check errors. Audit information must be supplied for policy changes.

## Test/Build Signals
Build signals include enabled and disabled NetLabel configs plus IPv4/IPv6 CALIPSO/CIPSO combinations. Runtime signals include successful mapping changes, socket/skb label set/get paths, cache invalidation/addition, category range walking, and correct `-ENOSYS` behavior when disabled.
