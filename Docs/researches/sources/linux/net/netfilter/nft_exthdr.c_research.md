# Research: sources/linux/net/netfilter/nft_exthdr.c

## Purpose
`nft_exthdr.c` implements the `exthdr` expression for reading protocol extension data and for modifying or stripping TCP options. It supports IPv6 extension headers, selected IPv4 options, TCP options, SCTP chunks, and optional DCCP option presence checks.

## Important APIs/data structures
The private structure is `struct nft_exthdr`, storing type, offset, length, operation, destination/source register, and flags. Important functions include `nft_exthdr_ipv6_eval()`, `nft_exthdr_ipv4_eval()`, `nft_exthdr_tcp_eval()`, `nft_exthdr_tcp_set_eval()`, `nft_exthdr_tcp_strip_eval()`, `nft_exthdr_sctp_eval()`, and `nft_exthdr_select_ops()`.

## Control flow
The select path chooses protocol-specific ops from `NFTA_EXTHDR_OP` and whether the rule uses source or destination registers. Generic init parses offset, length, flags, type, and destination register. TCP set init accepts only 2- or 4-byte writes at offsets beyond option kind/length. TCP strip init requires only a type. Evaluation locates the relevant header or option, stores presence booleans if requested, copies bytes to registers for get operations, updates TCP option bytes and checksum for set operations, or replaces TCP option bytes with NOPs while adjusting checksum for strip operations. Malformed or absent data usually causes `NFT_BREAK`; unwritable TCP strip paths drop because partial removal would be unsafe.

## Dependencies
The file depends on skb header access, IPv6 header walking, IPv4 option compilation, TCP checksum replacement helpers, SCTP chunk formatting, and optional DCCP headers.

## Integration points
It registers expression type `exthdr` with multiple ops selected dynamically. It writes nft registers for matching and mutates packets in-place for TCP option set/strip rules.

## Risks
Packet parsing must make finite progress even with zero-length TCP options, handled by `optlen()`. TCP mutation requires writable skb data and exact checksum deltas. Offset/length validation is intentionally narrow for setters; broader writes could corrupt option layout. IPv4 option parsing copies options because `__ip_options_compile()` mutates its buffer. DCCP option matching is marked deprecated and scheduled for removal in a warning.

## Test/build signals
Tests should include IPv6 extension read/presence, IPv4 RR/RA/SSRR/LSRR options, TCP option read/presence, TCP MSS reduction, TCP option strip, malformed/truncated headers, SCTP chunk reads, and optional DCCP presence when configured. Build should expose `exthdr` and compile both DCCP and non-DCCP configurations.
