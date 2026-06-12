# Research: sources/linux/net/core/utils.c

## Purpose

`utils.c` contains generic networking utility functions that are intentionally outside protocol-specific IPv4/IPv6 directories. It provides net warning ratelimiting, IPv4 and IPv6 literal parsing, address-with-scope construction, any-address detection, and transport checksum replacement helpers for address or checksum-diff updates.

## Important APIs/Data Structures

Exported APIs include `net_ratelimit`, `in_aton`, `in4_pton`, `in6_pton`, `inet_pton_with_scope`, `inet_addr_is_any`, `inet_proto_csum_replace4`, `inet_proto_csum_replace16`, and `inet_proto_csum_replace_by_diff`.

Important data structures include `DEFINE_RATELIMIT_STATE(net_ratelimit_state, 5 * HZ, 10)`, `struct sockaddr_storage`, `struct sockaddr_in`, `struct sockaddr_in6`, `struct sk_buff`, and checksum types such as `__sum16` and `__wsum`. The parser uses internal `IN6PTON_*` state bits and `xdigit2bin` to drive both IPv4 and IPv6 parsing.

## Control Flow

`net_ratelimit` simply calls the global ratelimit state. `in_aton` parses dotted IPv4 into a big-endian 32-bit address with minimal validation. `in4_pton` is stricter: it parses exactly four decimal octets, honors a delimiter, validates each octet as <=255, and optionally returns the parse end pointer.

`in6_pton` is a state-machine parser for IPv6 literals. It handles hexadecimal words, `::` compression, delimiters, and embedded IPv4 dotted tails by calling `in4_pton`. When compressed notation is present, it backfills zeros into the output buffer.

`inet_pton_with_scope` parses an optional port and dispatches to IPv4, IPv6, or either. IPv6 link-local addresses can include a `%scope`; the scope is resolved first by device name in the supplied net namespace and then as a numeric scope id. `inet_addr_is_any` tests IPv4 INADDR_ANY or IPv6 all-zero addresses.

Checksum helpers update transport checksums for IPv4 address changes, IPv6 address changes, or caller-supplied diffs. They distinguish `CHECKSUM_PARTIAL` from completed checksums and update `skb->csum` where IPv4 pseudoheader accounting requires it.

## Dependencies

The file depends on generic kernel string/ctype/hex helpers, ratelimit support, byte order helpers, IPv6 address classification, netdevice lookup for scoped addresses, skb checksum state, and socket/network namespace types.

## Integration Points

These utilities are used by networking code that needs address parsing without directly depending on the full protocol stack directory. Scoped IPv6 parsing integrates with network namespaces and devices. Checksum replacement helpers are shared by NAT, tunneling, routing, or protocol code that rewrites addresses or checksum-covered fields.

## Risks

Parser risks include accepting malformed input in `in_aton`, delimiter edge cases, incorrect embedded IPv4 length handling in `in6_pton`, and scope-id resolution races with device removal. Checksum risks are high because `CHECKSUM_PARTIAL` and `CHECKSUM_COMPLETE` require different updates; an incorrect branch silently corrupts packets. `inet_addr_is_any` warns on unexpected address families but otherwise returns false, so callers must validate families before relying on it.

## Test/Build Signals

Useful tests include valid and invalid IPv4 literals, IPv6 compressed forms, embedded IPv4 tails, delimiter handling, link-local `%ifname` and numeric scopes, AF_UNSPEC fallback order, and checksum updates under `CHECKSUM_NONE`, `CHECKSUM_COMPLETE`, and `CHECKSUM_PARTIAL`. Runtime ratelimit behavior can be observed by repeated guarded net warnings.
