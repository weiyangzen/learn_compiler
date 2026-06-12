# Research: sources/linux/net/netfilter/nft_payload.c

## Purpose
`nft_payload.c` implements the nftables `payload` expression for reading packet bytes into registers and writing register bytes back into packet headers. It covers link-layer, network, transport, and inner/tunnel payload bases, plus flow offload translation for common Ethernet, VLAN, IPv4, IPv6, TCP, and UDP fields.

## Important APIs/Data Structures
The read side uses `struct nft_payload` from the nf_tables core private expression layout. The write side defines `struct nft_payload_set`, carrying base, offset, length, source register, checksum type, checksum offset, and checksum flags. `nft_payload_eval()`, `nft_payload_set_eval()`, and `nft_payload_inner_eval()` are the runtime entry points. Netlink handling is described by `nft_payload_policy`; `nft_payload_select_ops()` chooses get, set, or fast get ops. Offload helpers populate `struct nft_flow_rule` through `NFT_OFFLOAD_MATCH*`.

## Control Flow
Initialization parses base, offset, length, and register attributes, then validates register access. Read evaluation resolves a byte offset from the requested payload base, handles VLAN tag reconstruction when hardware acceleration stripped a VLAN header, copies bytes with `skb_copy_bits()`, and breaks rule evaluation on failure. Set evaluation resolves the same bases, handles accelerated VLAN tag mutation, optionally computes old/new checksums, writes data through `skb_store_bits()`, and updates SCTP checksums when requested. Inner payload ops are initialized separately and are directly evaluated by inner/tunnel expression code.

## Dependencies
The file depends on skb header helpers, VLAN helpers, nf_tables register parsing/dumping, checksum helpers, SCTP checksum support, and flow dissector/offload interfaces.

## Integration Points
It registers `nft_payload_type` with `select_ops` and `inner_ops`. Other expressions consume registers populated here, while NAT, route, reject, and match expressions can depend on payload-derived protocol and address fields. Hardware offload integration is exposed through `.offload`.

## Risks
Offset arithmetic and length validation are security-sensitive because failures must turn into `NFT_BREAK`, not out-of-bounds access. Checksum handling is subtle across `CHECKSUM_PARTIAL`, `CHECKSUM_COMPLETE`, SCTP, pseudo-header updates, fragments, and inner headers. VLAN accelerated tags require special logic distinct from bytes present in the skb linear/nonlinear data. The local snapshot contains duplicated lines in `nft_payload_offload_mask()`, `nft_payload_fast_ops`, and a duplicated `goto err`; these are build-risk signals if not intentional in this learning corpus.

## Test/Build Signals
Build coverage should include `CONFIG_NF_TABLES`, flowtable offload, VLAN, SCTP, IPv6, and inner tunnel paths. Runtime tests should exercise payload load/store for aligned fast loads, unaligned arbitrary lengths, VLAN-tagged packets with hardware tags, checksum-updating header writes, fragments, and unsupported bases that should break evaluation.
