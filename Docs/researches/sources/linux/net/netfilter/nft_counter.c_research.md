# Research: sources/linux/net/netfilter/nft_counter.c

## Purpose
`nft_counter.c` implements nftables packet/byte counters as both expressions and stateful objects. It tracks per-CPU packet and byte counts, supports dump-with-reset, cloning, and hardware offload statistics accumulation.

## Important APIs/data structures
The main data structures are `struct nft_counter`, `struct nft_counter_tot`, and `struct nft_counter_percpu_priv`. Important functions include `nft_counter_do_eval()`, `nft_counter_fetch()`, `nft_counter_fetch_and_reset()`, `nft_counter_do_dump()`, `nft_counter_clone()`, and `nft_counter_offload_stats()`. A per-CPU `u64_stats_sync` protects 64-bit counter reads.

## Control flow
Init allocates per-CPU counter storage and optionally seeds the current CPU from `NFTA_COUNTER_PACKETS` and `NFTA_COUNTER_BYTES`. Evaluation disables bottom halves, updates the current CPU counters under `u64_stats_update_begin/end()`, and re-enables bottom halves. Dump aggregates all possible CPUs using retry loops; reset takes `nft_counter_lock`, fetches totals, then subtracts them from the current CPU. Clone snapshots aggregate totals into newly allocated per-CPU storage.

## Dependencies
The file depends on nf_tables expression/object APIs, `u64_stats_sync`, per-CPU allocation, and nf_tables offload plumbing through `struct flow_stats`.

## Integration points
It registers expression name `counter` with `NFT_EXPR_STATEFUL` and object type `NFT_OBJECT_COUNTER`. Offload integration reports no direct flow action but accepts offload and later folds device stats into software counters through `offload_stats`.

## Risks
Counter reset subtracts aggregate totals on the current CPU, so signed totals are used to tolerate cross-CPU deltas. Missing `nft_counter_init_seqcount()` would leave sync primitives uninitialized. Per-CPU allocation failures must unwind cleanly. Dump/reset races are controlled by sync counters and the control-plane spinlock, but totals are still snapshots under packet activity.

## Test/build signals
Build should expose `counter` and `NFT_OBJECT_COUNTER`. Runtime tests should cover expression counters, named counter objects, initial seeded values, reset dumps, clone/replace behavior, and offloaded flow stats being reflected in nft counter output.
