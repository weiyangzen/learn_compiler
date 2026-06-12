# Research: sources/linux/net/netfilter/nft_meta.c

## Purpose
`nft_meta.c` implements the `meta` expression for reading and setting packet metadata, plus inner metadata support for tunnel parsing and an optional secmark object.

## Important APIs/data structures
The expression private state is `struct nft_meta`. Optional secmark objects use `struct nft_secmark`. Key functions include `nft_meta_get_eval()`, `nft_meta_set_eval()`, `nft_meta_get_init()`, `nft_meta_set_init()`, `nft_meta_get_validate()`, `nft_meta_set_validate()`, `nft_meta_get_offload()`, `nft_meta_inner_eval()`, and secmark object callbacks.

## Control flow
Get init maps each metadata key to a register length and validates destination storage. Get eval reads skb length, protocol, nfproto, l4proto, priority, mark, interfaces, socket UID/GID, route class, secmark, packet type, CPU, cgroup, random value, secpath, interface kind, time, or secondary interface data. Set init accepts only mutable metadata keys and parses source registers, incrementing the trace static key for `NFT_META_NFTRACE`. Set eval writes mark, priority, pkt_type, nf_trace, or secmark. Validation restricts secpath, secondary interface, and packet type setters to hooks where the metadata is meaningful. Inner ops allow only protocol and l4proto reads from `nft_inner` context. Optional secmark objects translate security contexts to secids and assign skb secmark.

## Dependencies
The file depends on skb metadata, netdevice state, socket/file credentials under RCU assumptions, dst entries, cgroup classid, XFRM secpath, nft packet-info validation helpers, security secmark hooks, static keys, and offload dissector APIs.

## Integration points
It registers expression name `meta`, exposes exported helpers used by other modules, provides inner ops consumed by `nft_inner.c`, and conditionally registers `NFT_OBJECT_SECMARK`.

## Risks
Some metadata is available only on specific hooks or families, so validation prevents misleading reads or unsafe writes. Socket credential reads depend on RCU-lifetime guarantees. `nft_meta_pktinfo_may_update()` can update packet parsing for VLAN/PPPoE encapsulated IP. `NFT_META_NFTRACE` must balance static key inc/dec. Secmark object reset recomputes secid and can fail during dump.

## Test/build signals
Tests should cover representative get keys, mutable set keys, nftrace enable/disable, packet type hook restrictions, secpath and sdif validation, VLAN/PPPoE protocol/l4proto updates, inner meta protocol/l4proto, offload-supported keys, and optional secmark object behavior.
