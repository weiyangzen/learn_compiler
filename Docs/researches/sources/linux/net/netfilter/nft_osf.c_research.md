# Research: sources/linux/net/netfilter/nft_osf.c

## Purpose
`nft_osf.c` implements passive operating-system fingerprint matching for nftables through the `osf` expression. It inspects TCP SYN packets and stores a matched genre string in a destination register.

## Important APIs/data structures
The private structure is `struct nft_osf`, containing destination register, TTL option, and flags. Key functions are `nft_osf_eval()`, `nft_osf_init()`, `nft_osf_dump()`, and `nft_osf_validate()`.

## Control flow
Init requires destination register and TTL policy, parses optional flags, rejects unknown bits, and validates fixed-size string destination storage. Validation restricts use to IPv4, IPv6, or inet prerouting, local-in, or forward hooks. Evaluation requires a TCP packet, readable TCP header, and SYN set without ACK/RST/FIN. It computes TTL distance according to policy, calls `nf_osf_find()` with packet, header, options, and TTL data, and stores the fingerprint genre or an empty string.

## Dependencies
The file depends on TCP/IP header access, nfnetlink OS fingerprint data structures, `nf_osf_find()`, nf_tables register helpers, and hook validation.

## Integration points
It registers expression name `osf`. Userspace must provide OS fingerprint tables through the netfilter OSF infrastructure for meaningful matches.

## Risks
Only initial TCP SYN packets are fingerprinted; other packets intentionally produce empty results. Header parsing must handle truncated skb data. TTL option and flags shape matching behavior, so unsupported flags are rejected. Output is a fixed `NFT_OSF_MAXGENRELEN` string padded in the register.

## Test/build signals
Tests should cover IPv4/IPv6 SYN fingerprints, non-SYN packets returning empty strings, truncated TCP headers, TTL modes, flag validation, hook validation, and dumps of dreg/ttl/flags.
