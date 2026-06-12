# Research: sources/linux/net/netfilter/nft_range.c

## Purpose
`nft_range.c` implements the nftables `range` expression, comparing register data against an inclusive byte range. It supports equality-within-range and inequality-outside-range matching.

## Important APIs/Data Structures
`struct nft_range_expr` stores `data_from`, `data_to`, source register, byte length, and `enum nft_range_ops` operation. The exported runtime entry point is `nft_range_eval()`. Netlink parsing is governed by `nft_range_policy`, and expression behavior is registered through `nft_range_ops` and `nft_range_type`.

## Control Flow
Initialization requires source register, operation, lower bound, and upper bound attributes. It decodes both data blobs as `NFT_DATA_VALUE`, requires equal lengths, validates the source register load for that length, and accepts only `NFT_RANGE_EQ` or `NFT_RANGE_NEQ`. Evaluation performs two `memcmp()` calls against the source register bytes. For `EQ`, packets break when the value is below `from` or above `to`; for `NEQ`, packets break when the value falls inside the inclusive range. Dumping serializes the register, operation, and both data blobs.

## Dependencies
The file depends on nf_tables core data parsing/dumping helpers, register validation, netlink nested attributes, and bytewise comparison semantics.

## Integration Points
The expression registers as `"range"` and is typically paired with payload, meta, rt, socket, or other expressions that load bytes into registers before the range check. `nft_range_eval()` is non-static, allowing core or optimized paths to reference it.

## Risks
`memcmp()` gives lexicographic byte ordering, so callers must supply values in the intended endian/order representation. Initialization handles cleanup if parsing the second endpoint or later validation fails. There is no explicit check that `from <= to`; an inverted interval would make `EQ` impossible and `NEQ` broadly true under the implemented comparisons, so userspace should avoid malformed ranges.

## Test/Build Signals
Tests should cover inclusive lower and upper endpoints, below/above values, `NEQ`, mismatched endpoint lengths, invalid operation values, missing attributes, register bounds checking, and endian-sensitive multi-byte ranges.
