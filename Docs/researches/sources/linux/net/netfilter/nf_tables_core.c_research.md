# Research: sources/linux/net/netfilter/nf_tables_core.c

## Purpose
`nf_tables_core.c` is the nftables packet evaluation engine. It walks the datapath rule blob selected by the per-net generation cursor, evaluates expressions against `struct nft_regs`, handles rule verdicts, chain jumps and gotos, tracing, and base-chain policy/counter updates. It also registers the built-in expression and object types used by the core nftables module.

## Important APIs/Data Structures
- `nft_do_chain(struct nft_pktinfo *pkt, void *priv)` is the exported hook entry for nftables chain evaluation.
- `struct nft_regs` carries expression data registers and the current verdict.
- `struct nft_rule_blob`, `struct nft_rule_dp`, and the local expression iteration macros provide compact datapath traversal.
- `struct nft_jumpstack` stores the next rule on `NFT_JUMP` so `NFT_RETURN` can resume the caller chain.
- `nft_cmp_fast_ops`, `nft_cmp16_fast_ops`, `nft_bitwise_fast_ops`, and `nft_payload_fast_ops` are recognized for direct inlined evaluation in the hot path.
- `nft_basic_types[]` and `nft_basic_objects[]` define expression/object registrations performed by `nf_tables_core_module_init()`.

## Control Flow
`nft_do_chain()` initializes trace state, chooses `chain->blob_gen_0` or `blob_gen_1` using `net->nft.gencursor`, then iterates rules until the sentinel rule. Each expression either uses a local fast evaluator or calls `expr_call_ops_eval()`, which can avoid retpoline overhead for known evaluator functions when supported. `NFT_BREAK` skips the current rule, `NFT_CONTINUE` traces and moves to the next rule, and final verdict handling maps netfilter verdicts, nftables jump/goto/return semantics, and base-chain policy. Chain counters are updated only through the static key `nft_counters_enabled`.

## Dependencies
The file depends on nftables core headers, `nfnetlink` for trace messaging, `nf_log`, and built-in expression/object definitions declared elsewhere. Optional retpoline mitigation code uses `CONFIG_MITIGATION_RETPOLINE` and `X86_FEATURE_RETPOLINE`.

## Integration Points
Chain-type hook wrappers in the `nft_chain_*` files call `nft_do_chain()`. Trace integration calls `nft_trace_init()` and `nft_trace_notify()` from `nf_tables_trace.c`. Module init/exit is called from the broader nf_tables module to register or unregister baseline expressions and objects.

## Risks
The fast path relies on correct rule blob layout and sentinel handling. Jump recursion is bounded by `NFT_JUMP_STACK_SIZE`; overflow drops packets. Any expression that sets unexpected verdict values triggers warnings. The payload fast path assumes sufficient linear skb data and falls back to the generic evaluator when L4 metadata or bounds checks fail.

## Test/Build Signals
Build coverage depends on nftables core configuration and optional retpoline/static-key paths. Runtime signals include nftables rules that exercise accept/drop/queue/jump/goto/return, tracing with `nf_trace`, and rules using fast cmp/bitwise/payload expressions. Registration failures in `nf_tables_core_module_init()` unwind previously registered expression and object types.
