# Research: sources/linux/net/netfilter/nft_masq.c

## Purpose
`nft_masq.c` implements the nftables `masq` expression for IPv4, IPv6, and inet masquerading in NAT postrouting.

## Important APIs/data structures
Private state is `struct nft_masq`, storing NAT flags and optional source registers for protocol min/max. Key functions are `nft_masq_init()`, `nft_masq_eval()`, `nft_masq_validate()`, `nft_masq_dump()`, and per-family destroy/module registration helpers.

## Control flow
Init parses optional NAT range flags and optional protocol min/max registers, defaulting max to min when only min is provided, then obtains conntrack namespace support. Validate requires a NAT chain dependency and postrouting hook. Evaluation builds `struct nf_nat_range2`, loads optional protocol range, and calls IPv4 or IPv6 masquerade helper based on packet family, storing the returned verdict. Module init registers IPv6, inet, and IPv4 expression variants and masquerade inet notifiers.

## Dependencies
The file depends on nf_tables, nf_nat, nf_nat_masquerade, conntrack namespace get/put, per-family config symbols, and masquerade notifier registration.

## Integration points
It registers family-specific expression name `masq` for IPv4, optional IPv6, and optional inet. It integrates with NAT chain validation and masquerade device/address-change notifiers.

## Risks
Masquerade is valid only in NAT postrouting; wrong hook placement would produce invalid NAT behavior. Namespace get/put uses the family passed at init/destroy, including inet variants. Optional protocol registers must contain 16-bit transport values. Module init unwind must unregister only the variants successfully registered.

## Test/build signals
Runtime tests should cover IPv4, IPv6, and inet masquerade, protocol port ranges, NAT flags, invalid hook rejection, conntrack namespace ref cleanup, notifier registration failure unwind, and module unload.
