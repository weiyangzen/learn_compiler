# Research: sources/linux/net/ipv4/cipso_ipv4.c

## Purpose
This file implements CIPSO/IPv4 label handling for NetLabel. It manages Domain of Interpretation definitions, maps between local LSM security attributes and network CIPSO tags, validates and parses CIPSO IPv4 options, caches label mappings, attaches/removes CIPSO options on sockets, request sockets, and skbs, and emits ICMP errors for rejected labeled packets.

## Important APIs and Data Structures
- `cipso_v4_doi_list` plus `cipso_v4_doi_list_lock` store configured DOI definitions under RCU.
- `struct cipso_v4_map_cache_bkt` and `struct cipso_v4_map_cache_entry` implement a per-bucket label mapping cache keyed by raw CIPSO option bytes.
- Tunables include `cipso_v4_cache_enabled`, `cipso_v4_cache_bucketsize`, `cipso_v4_rbm_optfmt`, and `cipso_v4_rbm_strictvalid`.
- DOI APIs include `cipso_v4_doi_add()`, `cipso_v4_doi_remove()`, `cipso_v4_doi_getdef()`, `cipso_v4_doi_putdef()`, `cipso_v4_doi_walk()`, and `cipso_v4_doi_free()`.
- Validation/parsing APIs include `cipso_v4_optptr()`, `cipso_v4_validate()`, `cipso_v4_getattr()`, and `cipso_v4_error()`.
- Attribute mutation APIs include `cipso_v4_sock_setattr()`, `cipso_v4_sock_delattr()`, `cipso_v4_req_setattr()`, `cipso_v4_req_delattr()`, `cipso_v4_skbuff_setattr()`, and `cipso_v4_skbuff_delattr()`.

## Control Flow
Initialization allocates cache buckets in `cipso_v4_init()`. DOI add validates DOI number, mapping type, and tag compatibility, sets the reference count, adds the DOI under the spinlock, and audits success/failure. DOI removal unlinks the DOI, drops a reference, invalidates caches on final put, and frees through RCU.

Outbound label generation starts with `cipso_v4_genopt()`, which tries configured tag types until one can encode the supplied `netlbl_lsm_secattr`. Tag generators map MLS levels/categories from host to network representation for restricted bitmap, enumerated, ranged, or local secid tags, then write the CIPSO option header. Socket/request setters allocate and install `ip_options_rcu`; skb setter rewrites the live IP header and checksum.

Inbound processing finds CIPSO options with `cipso_v4_optptr()`, validates DOI/tag structure and tag-specific constraints in `cipso_v4_validate()`, then `cipso_v4_getattr()` checks the cache or parses the tag into LSM attributes. Skb/socket delete paths remove CIPSO options, adjust option offsets/header length, and update checksums.

## Dependencies
The file depends on NetLabel data structures and category maps, LSM security attributes, IPv4 options, skb header mutation, ICMP, RCU/list/spinlock primitives, audit logging, jhash, and unaligned big-endian helpers.

## Integration Points
The IPv4 Makefile builds this file under `CONFIG_NETLABEL`. NetLabel control-plane code supplies DOI definitions and calls DOI APIs. IPv4 input option validation uses `cipso_v4_validate()`, security hooks use get/set/delete helpers, and packet rejection paths can call `cipso_v4_error()`.

## Risks
CIPSO parsing is security-sensitive: length, alignment, DOI lookup, tag ordering, local-only tags, and category range validation must reject malformed or unauthorized labels. Header rewriting on live skbs must preserve headroom, `ihl`, total length, padding, option offsets, and checksum. Cache entries hold referenced LSM cache data and must be invalidated when DOI definitions disappear. The implementation assumes one tag per option in generation/parsing comments. The inspected source contains duplicated text around DOI lookup and socket option replacement plus a stray duplicated comment terminator, which are strong build/review signals for this snapshot.

## Test and Build Signals
Build signals include `CONFIG_NETLABEL`, NetLabel headers, and successful `subsys_initcall(cipso_v4_init)`. Runtime tests should cover DOI add/remove/walk auditing, cache add/check/invalidate, all supported tag types, invalid DOI/tag/length/category inputs, loopback-only local tags, socket/request/skb set and delete paths, checksum/header-length correctness, and ICMP administrative-prohibited error behavior.
