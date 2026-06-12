# Research: sources/linux/net/netfilter/nft_ct.c

## Purpose
`nft_ct.c` implements nftables conntrack access and mutation through the `ct` expression, the `notrack` expression, and conntrack-related objects for helpers, expectations, and optional timeouts. It is the main bridge between nftables rule evaluation and nf_conntrack state.

## Important APIs/data structures
Important private structures include `struct nft_ct`, `struct nft_ct_helper_obj`, `struct nft_ct_timeout_obj`, and `struct nft_ct_expect_obj`. Key functions are `nft_ct_get_eval()`, `nft_ct_set_eval()`, `nft_ct_set_zone_eval()`, `nft_ct_get_init()`, `nft_ct_set_init()`, `nft_notrack_eval()`, `nft_ct_helper_obj_eval()`, `nft_ct_expect_obj_eval()`, and optional `nft_ct_timeout_obj_eval()`. The zone setter uses per-CPU conntrack templates under `CONFIG_NF_CONNTRACK_ZONES`.

## Control flow
The select path chooses get, fast get, set, or zone-set ops from `NFTA_CT_DREG`, `NFTA_CT_SREG`, and `NFTA_CT_KEY`. Get init determines result length by key, validates direction use, obtains any required labels support, stores into a destination register, and enables conntrack namespace support. Evaluation handles state even without a conntrack entry, then reads status, mark, secmark, expiration, helper, labels, accounting counters, protocol fields, zone, ID, or tuple fields. Set init validates mutable keys and reads values from source registers. Set eval updates mark, secmark, labels, event masks, or zone templates. Objects assign helpers, create expectations, or attach timeout policy to unconfirmed connections. Module init registers expressions and objects in dependency order.

## Dependencies
The file depends on nf_tables core, conntrack core, accounting, tuple access, helpers, events, labels, timeout, expectations, sequence adjustment, and namespace get/put APIs. Many code paths are compiled conditionally by conntrack config symbols.

## Integration points
It registers expression names `ct` and `notrack`, object types `NFT_OBJECT_CT_HELPER`, `NFT_OBJECT_CT_TIMEOUT`, and `NFT_OBJECT_CT_EXPECT`, and calls exported fast eval from `nft_ct_fast.c` when retpoline mitigation is enabled.

## Risks
Conntrack reference and namespace lifetimes are complex across init error paths and object destroy paths. Zone template handling must avoid reuse while an skb is queued to userspace. Helper assignment before confirmation can require seqadj extension when NAT is active. Timeout and helper destroy paths call `nf_queue_nf_hook_drop()` to avoid queued skb use-after-free scenarios. Direction and family validation prevent reading tuple fields with the wrong address size.

## Test/build signals
Build signals include successful compilation under combinations of mark, secmark, labels, zones, events, timeout, and fast-eval config. Runtime tests should cover ct state/direction/status, mark and labels set/get, tuple reads for IPv4/IPv6, zone assignment before tracking, `notrack`, helper object assignment, expectation object limits, timeout object attachment, and module unload after queued packets.
