# Research: sources/linux/net/netfilter/nft_immediate.c

## Purpose
`nft_immediate.c` implements the `immediate` expression, copying constant nft data into a register. It also manages verdict data such as jumps and gotos to bound chains.

## Important APIs/data structures
The expression uses `struct nft_immediate_expr`, `struct nft_data`, and `struct nft_data_desc`. Key functions are `nft_immediate_eval()`, `nft_immediate_init()`, `nft_immediate_activate()`, `nft_immediate_deactivate()`, `nft_immediate_destroy()`, `nft_immediate_validate()`, and offload helpers for verdicts.

## Control flow
Init determines value vs verdict type from the destination register, initializes `nft_data`, parses the destination register store, and binds jump/goto chains. Evaluation copies the stored data into the destination register. Activation holds referenced data and activates rules in bound chains. Deactivation handles transaction phases: prepare error unbinds, prepare deactivates nested rules, and commit removes bound chains and decrements table use. Destroy releases bound-chain rules when necessary. Offload supports immediate constants in offload registers and accept/drop verdict actions.

## Dependencies
The file depends on nf_tables data initialization/release/hold, chain binding and validation, transaction phases, rule expression activation/deactivation, and flow action offload APIs.

## Integration points
It registers expression name `immediate`. It is fundamental to verdict maps, jumps/gotos, literal value loads, and hardware offload of constants or accept/drop verdicts.

## Risks
Bound chain lifecycle is subtle across construction failures, transaction aborts, and rule deletion. Verdict recursion validation increments context level and must avoid leaving it unbalanced on errors. Offload only supports accept/drop verdicts, so other verdicts must fail cleanly.

## Test/build signals
Tests should cover immediate value loads, verdict loads, jump/goto chain binding, bound chain activation/deactivation on commit and abort, deletion of bound chains, validation recursion, and offload behavior for constants and accept/drop verdicts.
