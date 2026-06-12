# Research: sources/linux/net/netfilter/nft_synproxy.c

## Purpose
`nft_synproxy.c` implements the nftables `synproxy` expression and `NFT_OBJECT_SYNPROXY` object. It intercepts TCP SYN/ACK handshakes in IPv4, IPv6, and inet rules to answer client SYNs with SYN cookies and validate the final ACK before allowing connection tracking to proceed.

## Important APIs/Data Structures
The private state is `struct nft_synproxy`, a wrapper around `struct nf_synproxy_info` containing MSS, window scale, and option flags. The netlink policy accepts `NFTA_SYNPROXY_MSS`, `NFTA_SYNPROXY_WSCALE`, and `NFTA_SYNPROXY_FLAGS`. Runtime behavior is built around `synproxy_parse_options()`, `synproxy_send_client_synack{,_ipv6}()`, `synproxy_recv_client_ack{,_ipv6}()`, `nf_ct_netns_get()`, and `nf_synproxy_ipv{4,6}_init/fini()`.

## Control Flow
Initialization parses netlink attributes, gets conntrack for the rule family, and initializes IPv4, IPv6, or both synproxy per-net state. Evaluation rejects non-TCP with `NFT_BREAK`, drops checksum or option parse failures, then dispatches by `skb->protocol`. A SYN generates a SYNACK, consumes the skb, and returns `NF_STOLEN`; a valid ACK is also stolen; an invalid ACK is dropped. Expression and object paths share the same init, destroy, dump, and eval helpers, while object update uses `WRITE_ONCE()` to replace `nf_synproxy_info`.

## Dependencies
This file depends on nf_tables core, conntrack, `nf_conntrack_synproxy`, and IPv4/IPv6 synproxy helpers. IPv6 support is conditional on `CONFIG_NF_TABLES_IPV6`.

## Integration Points
The module registers both an nft expression named `synproxy` and an nft object type `NFT_OBJECT_SYNPROXY`. Validation restricts use to IPv4, IPv6, and inet families and only `LOCAL_IN` or `FORWARD` hooks.

## Risks
Error handling must balance conntrack references and synproxy init per family; inet init has a partial-failure unwind for IPv4. Packet ownership is transferred on `NF_STOLEN`, so callers must not continue processing consumed skbs. Option masking and timestamp-cookie setup must stay consistent with the shared synproxy code.

## Test/Build Signals
Useful signals are module build with and without IPv6 nftables, nft rule insertion/dump for expression and object forms, SYN/SYNACK/ACK traffic through `LOCAL_IN` and `FORWARD`, checksum-failure drops, and unload tests confirming conntrack/synproxy teardown.
