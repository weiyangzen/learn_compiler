# Research: sources/linux/net/netfilter/nft_dup_netdev.c

## Purpose
`nft_dup_netdev.c` implements the netdev-family `dup` expression, duplicating a packet to an output interface selected from an nft register.

## Important APIs/data structures
The private state is `struct nft_dup_netdev` with `sreg_dev`. Main functions are `nft_dup_netdev_eval()`, `nft_dup_netdev_init()`, `nft_dup_netdev_dump()`, and `nft_dup_netdev_offload()`.

## Control flow
Init requires `NFTA_DUP_SREG_DEV` and validates a register load of `sizeof(int)`. Evaluation reads the output interface index from that register and calls `nf_dup_netdev_egress(pkt, oif)`. Dump emits the register. Offload reads the register value from the offload context and emits a `FLOW_ACTION_MIRRED` action through the shared netdev forwarding/duplication offload helper.

## Dependencies
The file depends on nf_tables core, nf_tables offload, and `nf_dup_netdev` helpers. It is registered only for `NFPROTO_NETDEV`.

## Integration points
It registers expression name `dup` with netdev family alias `MODULE_ALIAS_NFT_AF_EXPR(5, "dup")`. It integrates with hardware offload through `nft_fwd_dup_netdev_offload()`.

## Risks
The oif register must contain a valid interface index; this file does not resolve or validate the device at init time. Duplication side effects happen without changing the nft verdict, so later expressions still run. Offload correctness depends on register materialization before the dup expression.

## Test/build signals
Build requires netdev nftables and `nf_dup_netdev`. Runtime signals include duplicating ingress/egress netdev packets to a configured interface, dump showing the source register, and offload producing mirror actions when supported.
