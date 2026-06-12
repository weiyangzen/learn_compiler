# Research: sources/linux/net/netfilter/nft_last.c

## Purpose
`nft_last.c` implements the stateful `last` expression, recording whether a rule has matched and how long ago the last match occurred.

## Important APIs/data structures
The state uses `struct nft_last` with `jiffies` and `set`, referenced by `struct nft_last_priv`. Key functions are `nft_last_init()`, `nft_last_eval()`, `nft_last_dump()`, `nft_last_destroy()`, and `nft_last_clone()`.

## Control flow
Init allocates zeroed state, optionally imports `NFTA_LAST_SET` and `NFTA_LAST_MSECS`, and converts milliseconds to jiffies by recording a past timestamp. Evaluation updates `last->jiffies` to current `jiffies` and sets the flag. Dump reads state with `READ_ONCE()`, detects time wrap by `time_before(jiffies, last_jiffies)`, clears invalid state, and emits set plus elapsed milliseconds. Clone allocates fresh state and copies fields.

## Dependencies
The file depends on nf_tables expression registration, jiffies timekeeping, `nf_msecs_to_jiffies64()`, and netlink dump helpers.

## Integration points
It registers expression name `last` with `NFT_EXPR_STATEFUL`. It has no object form and no module init here, implying registration is performed by broader nf_tables core linkage for built-in expression types in this source subset.

## Risks
State is shared across CPUs without locking and intentionally uses `READ_ONCE/WRITE_ONCE`; precise per-packet ordering is not guaranteed. Time wrap clears state in dump. Clone copies current timestamp rather than resetting, preserving visible state during replacement.

## Test/build signals
Runtime tests should cover initial unset dump, match then elapsed time dump, imported set/msecs values, clone during rule replacement, and jiffies wrap handling if testable.
