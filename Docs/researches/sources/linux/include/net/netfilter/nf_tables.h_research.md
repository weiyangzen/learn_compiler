# Research: sources/linux/include/net/netfilter/nf_tables.h

## Purpose
Defines the core nftables kernel ABI: packet metadata, register/data model, expression/set/object/chain/table/flowtable structures, transaction objects, generation masks, tracing, garbage collection batches, and registration APIs.

## Important APIs/Data Structures
Important structures include `nft_pktinfo`, `nft_verdict`, `nft_data`, `nft_regs`, `nft_ctx`, `nft_set`, `nft_set_ops`, `nft_expr_type`, `nft_expr_ops`, `nft_rule`, `nft_chain`, `nft_base_chain`, `nft_table`, `nft_object`, `nft_object_ops`, `nft_flowtable`, `nft_traceinfo`, and many `nft_trans_*` transaction containers. APIs parse and dump data/registers, allocate and destroy set elements, register chain/expression/object/flowtable types, run `nft_do_chain()`, notify traces, queue GC batches, convert jiffies/milliseconds, request modules, and fetch `nftables_pernet` state.

## Control Flow
Packet flow enters with `nft_pktinfo`, evaluates a base chain via `nft_do_chain()`, iterates compact rule/expression blobs, updates registers and verdicts, optionally looks up sets/objects/flowtables, and emits trace notifications. Control-plane flow builds contexts from netlink, validates expressions and sets, records `nft_trans` objects, toggles next-generation genmasks, commits or aborts transaction lists, then frees deferred objects and GC batches.

## Dependencies
Depends on netfilter, netlink attribute policies, rhashtable/rhltable, RCU, pernet generic storage, modules, sk_buffs, net devices, flowtable definitions, nf hook ops, and UAPI nftables constants.

## Integration Points
This header is the main integration point for nftables expression modules, set backends, object modules, chain types, flowtable offload, netlink control plane, trace events, and per-network namespace nftables state.

## Risks
Generation-mask logic is subtle: active/inactive bits are inverted and transaction phases must agree. Flexible layouts for expressions, rules, sets, and extensions rely on exact alignment and size calculations. Reference counters for table/set/chain/object use can overflow or underflow if not paired. Netlink parsing policies gate untrusted input. GC batches, dead element bits, and RCU destruction need careful lifetime ordering.

## Test/Build Signals
Build signals include expression/object/set modules resolving the registration APIs and `CONFIG_NF_TABLES` generation helpers. Runtime signals include successful netlink create/update/delete transactions, correct abort behavior, packet verdicts from rule evaluation, trace notifications, set GC, module autoloads through aliases, and namespace cleanup flushing pending transactions.
