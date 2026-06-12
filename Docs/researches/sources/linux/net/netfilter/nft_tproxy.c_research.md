# Research: sources/linux/net/netfilter/nft_tproxy.c

## Purpose
`nft_tproxy.c` implements the nftables `tproxy` expression. It assigns eligible TCP or UDP packets to a transparent local socket, optionally using address and port values loaded from nft registers.

## Important APIs/Data Structures
`struct nft_tproxy` stores source register numbers for address and port plus the configured family. Netlink attributes are `NFTA_TPROXY_FAMILY`, `NFTA_TPROXY_REG_ADDR`, and `NFTA_TPROXY_REG_PORT`. Evaluation uses `nf_tproxy_get_sock_v4/v6()`, `nf_tproxy_laddr4/6()`, `nf_tproxy_handle_time_wait4/6()`, `nf_tproxy_sk_is_transparent()`, and `nf_tproxy_assign_sock()`.

## Control Flow
Init requires a family and at least an address or port register. It validates the rule family, rejects unspecified family with an address register, enables IPv4 and/or IPv6 defragmentation, and parses register loads sized to the address family. Evaluation dispatches by packet family and configured family. The IPv4/IPv6 evaluators reject non-TCP/UDP or fragmented packets, read the transport ports, first look for an established socket, then use the requested local address/port to look for a listener, handling TCP `TIME_WAIT` specially. A transparent socket is assigned to the skb; otherwise evaluation breaks.

## Dependencies
The file depends on nf_tables core, `nf_tproxy`, TCP/UDP socket lookup helpers, and IPv4/IPv6 defragmentation helpers. IPv6 logic is compiled only with `CONFIG_NF_TABLES_IPV6`.

## Integration Points
The expression is registered as `tproxy`. Validation restricts it to IPv4, IPv6, or inet chains at `NF_INET_PRE_ROUTING`, matching transparent proxy requirements before routing.

## Risks
Defragmentation enable/disable must remain balanced with the configured family. Register length mismatches can corrupt address interpretation, so init validation is critical. Runtime silently returns `NFT_BREAK` for unsupported packets or missing transparent listeners, which can interact with later rule evaluation.

## Test/Build Signals
Build with IPv4-only and IPv6-enabled configs. Exercise nft insertion for address-only, port-only, and address+port forms; verify dump output; test TCP, UDP, fragments, `TIME_WAIT`, and non-transparent listener cases from prerouting.
