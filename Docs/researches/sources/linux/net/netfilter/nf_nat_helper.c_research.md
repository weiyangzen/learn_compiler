# Research: sources/linux/net/netfilter/nf_nat_helper.c

## Purpose
`nf_nat_helper.c` provides generic payload mangling, checksum recalculation, TCP sequence adjustment, and expectation NAT-follow behavior used by protocol-specific NAT helpers.

## Important APIs/data structures
- `__nf_nat_mangle_tcp_packet()` rewrites TCP payload bytes and optionally records sequence adjustment.
- `nf_nat_mangle_udp_packet()` rewrites UDP payload bytes and updates UDP length/checksum.
- `nf_nat_follow_master()` initializes NAT for expected related conntracks based on the master connection.
- `nf_nat_exp_find_port()` reserves an expectation port, trying the original port first and then bounded random alternatives.

## Control flow
Payload mangling first ensures the full skb is writable, expands tailroom if the replacement is longer, moves bytes after the match, copies replacement bytes, adjusts skb length and IP/IPv6 length fields, then recalculates TCP or UDP checksums. TCP mangling also records sequence adjustment when requested and replacement length changes.

`nf_nat_follow_master()` applies source NAT to the address where the master sends traffic and destination NAT to the saved expected protocol/address. Port reservation loops over `nf_ct_expect_related()`, returning the selected port or zero if no available expectation can be installed.

## Dependencies
The file depends on skb writable/expansion helpers, conntrack helpers and expectations, conntrack sequence adjustment, NAT setup and checksum recalculation from `nf_nat_proto.c`, and TCP/UDP header definitions.

## Integration points
Amanda, FTP, IRC, and other NAT helper modules call these exported helpers. NAT core registers a named expectation function that points to `nf_nat_follow_master()`.

## Risks
Payload mangling assumes linear data after `skb_ensure_writable()` and must avoid exceeding the IPv4 length limit. Replacement length changes can break TCP streams unless sequence adjustment is installed consistently. UDP zero-checksum behavior must be preserved unless partial checksum state requires recalculation. Expectation port search is bounded and may fail under port exhaustion.

## Test/build signals
Runtime tests should exercise longer, shorter, and same-length payload rewrites over IPv4 and IPv6, TCP sequence adjustment, UDP checksum and zero-checksum cases, and expectation port collision. Build coverage should include NAT helpers and sequence adjustment.
