# Research: sources/linux/net/netfilter/nft_ct_fast.c

## Purpose
`nft_ct_fast.c` provides a small exported fast conntrack getter for selected `ct` keys when `CONFIG_NFT_CT` is enabled. It avoids the larger switch and indirect path in `nft_ct.c` for common fields.

## Important APIs/data structures
The only exported function is `nft_ct_get_fast_eval()`. It consumes `struct nft_ct` private data, writes to `struct nft_regs`, and reads `struct nf_conn` state through `nf_ct_get()`.

## Control flow
Evaluation first handles `NFT_CT_STATE`, returning tracked, untracked, or invalid state bits even when no conntrack object exists. For all other fast keys, no conntrack entry produces `NFT_BREAK`. Supported fast keys are direction, status, mark, and secmark, gated by corresponding config options. Unsupported keys trigger `WARN_ON_ONCE()` and break rule evaluation.

## Dependencies
It depends on nf_tables core register helpers and nf_conntrack. The file is compiled only inside `#if IS_ENABLED(CONFIG_NFT_CT)`, and mark/secmark cases depend on conntrack config symbols.

## Integration points
`nft_ct.c` selects these ops under `CONFIG_MITIGATION_RETPOLINE` for state, direction, status, mark, and secmark reads. The symbol is exported with `EXPORT_SYMBOL_GPL`.

## Risks
This file must remain behaviorally aligned with the corresponding cases in `nft_ct_get_eval()`. Any new fast key must have identical no-ct and register-width semantics. Direct reads of mark/secmark must match synchronization expectations used elsewhere.

## Test/build signals
Build with `CONFIG_NFT_CT` and retpoline mitigation should resolve `nft_ct_get_fast_eval`. Runtime comparison between normal and fast selected keys should produce identical nft register values and verdicts for tracked, untracked, and invalid packets.
