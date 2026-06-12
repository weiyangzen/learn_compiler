# Research: sources/linux/net/netfilter/nft_quota.c

## Purpose
`nft_quota.c` implements stateful nftables quota matching both as an inline expression and as a named nftables object. It counts packet bytes against a configured quota, optionally inverts match semantics, reports depletion for objects, and supports reset-on-dump behavior.

## Important APIs/Data Structures
`struct nft_quota` stores an atomic quota limit, flags, and a separately allocated atomic consumed counter. Shared helpers include `nft_overquota()`, `nft_quota_do_eval()`, `nft_quota_do_init()`, `nft_quota_do_dump()`, and `nft_quota_do_destroy()`. The object path uses `nft_quota_obj_ops`; the expression path uses `nft_quota_ops`. `NFT_QUOTA_DEPLETED_BIT` records whether depletion notification has already been emitted.

## Control Flow
Initialization requires `NFTA_QUOTA_BYTES`, rejects quotas above `S64_MAX`, validates optional consumed bytes and flags, allocates the consumed counter, and initializes atomics. Evaluation atomically adds `skb->len` to consumed and sets `NFT_BREAK` when over-quota state XOR invert flag is true. Object evaluation additionally sends an object notification on first depletion. Dumping optionally resets consumed bytes, caps reported consumed value at the quota boundary, and adds `NFT_QUOTA_F_DEPLETED` when appropriate. Module init registers the object type first, then the expression type.

## Dependencies
The file depends on nf_tables expression/object APIs, atomic64 operations, netlink u64/u32 attributes, skb length accounting, and object notification support.

## Integration Points
The `"quota"` expression has `NFT_EXPR_STATEFUL`; the quota object is exposed as `NFT_OBJECT_QUOTA`. Rules can embed quotas directly or refer to named objects through standard nf_tables object machinery. Clone support copies quota state for expression duplication.

## Risks
Every evaluated packet increments consumed even after depletion, so dump intentionally caps user-visible consumed bytes. Concurrent updates rely on atomic counters but quota/object update replaces limit and flags without copying consumed. Reset dumps clear depletion notification state, which affects future notifications. Initialization rejects user-supplied depleted flags, keeping depletion as kernel-maintained state.

## Test/Build Signals
Build should cover nf_tables object and expression registration. Runtime tests should cover normal and inverted quotas, initial consumed values, over-quota transition, depletion notification once per reset period, reset dumps, object update preserving consumed bytes, expression clone allocation failure, and invalid quota/flag attributes.
