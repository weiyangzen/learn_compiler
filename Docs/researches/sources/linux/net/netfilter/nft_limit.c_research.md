# Research: sources/linux/net/netfilter/nft_limit.c

## Purpose
`nft_limit.c` implements rate limiting for nftables as both an expression and an object. It supports packet-rate and byte-rate token buckets with optional burst and inverted semantics.

## Important APIs/data structures
Shared token state is `struct nft_limit`, while `struct nft_limit_priv` stores configuration and `struct nft_limit_priv_pkts` adds packet cost. Key functions are `nft_limit_eval()`, `nft_limit_init()`, `nft_limit_dump()`, packet/byte expression init/eval paths, and object packet/byte ops.

## Control flow
Init requires rate and unit, validates nonzero rate, converts unit seconds to nanoseconds, applies default packet burst, computes token bucket size with overflow checks, parses inversion, allocates shared state, initializes tokens and timestamp, and initializes the spinlock. Evaluation refills tokens based on elapsed nanoseconds, clamps to max, subtracts packet or byte cost, and returns whether rule evaluation should break under inversion. Select ops choose packet or byte variants for both expression and object paths.

## Dependencies
The file depends on nf_tables expression/object registration, ktime nanosecond clock, spinlocks with bottom halves disabled, netlink conversions, and overflow helper APIs.

## Integration points
It registers expression name `limit` with `NFT_EXPR_STATEFUL` and object type `NFT_OBJECT_LIMIT`. Object references can apply shared rate limits across rules.

## Risks
Token math uses 64-bit arithmetic and explicit overflow checks; missing checks could wrap limits. Byte evaluation multiplies `nsecs * skb->len`, which assumes earlier initialization kept ranges sane. Inversion flips pass/break semantics and is easy to misinterpret. Clone resets available tokens to full bucket rather than copying current depletion.

## Test/build signals
Tests should cover packet and byte modes, default and explicit burst, inverted matching, zero rate rejection, overflow rejection, clone behavior, object and expression variants, and dump round trips for rate/unit/burst/type/flags.
