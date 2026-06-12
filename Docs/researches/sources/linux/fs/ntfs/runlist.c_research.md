# Research: sources/linux/fs/ntfs/runlist.c

## Purpose
`runlist.c` implements in-memory VCN-to-LCN runlist manipulation and NTFS mapping-pairs compression/decompression. It is the storage mapping engine for non-resident attributes, sparse regions, delayed allocation markers, hole punching, insertion, truncation, and collapse operations.

## Important APIs/Data Structures
- `ntfs_runlists_merge()` merges newly decoded or newly allocated runs into an existing `struct runlist`.
- `ntfs_mapping_pairs_decompress()` decodes on-disk mapping pairs into `struct runlist_element` arrays.
- `ntfs_rl_vcn_to_lcn()` and `ntfs_rl_find_vcn_nolock()` query runlists.
- `ntfs_get_size_for_mapping_pairs()` and `ntfs_mapping_pairs_build()` size and encode mapping pairs for attribute records.
- `ntfs_rl_truncate_nolock()`, `ntfs_rl_sparse()`, and `ntfs_rl_get_compressed_size()` inspect or resize mappings.
- `ntfs_rl_insert_range()`, `ntfs_rl_punch_hole()`, and `ntfs_rl_collapse_range()` edit ranges and return extracted punched/collapsed runs where applicable.

Important structures are `struct runlist`, `struct runlist_element`, and negative LCN sentinels such as `LCN_HOLE`, `LCN_RL_NOT_MAPPED`, `LCN_ENOENT`, and `LCN_DELALLOC`.

## Control Flow
Mapping-pairs decompression walks the byte stream from an attribute record, decodes signed run lengths and LCN deltas, builds monotonically increasing VCN runs, inserts holes for sparse mappings, validates overflow and `highest_vcn`, appends not-mapped or terminator runs, and optionally merges with an old runlist.

Mapping-pairs build walks a fully mapped runlist range, emits minimal signed little-endian length and LCN-delta fields, treats holes specially on NTFS 3+, tracks delayed allocation clusters, and reports `-ENOSPC` as partial progress through stop pointers.

Merge/edit helpers use small internal primitives for realloc, memmove, copy, mergeability checks, append/insert/replace/split, and range restructuring. Truncate either shortens existing mappings and adds an `LCN_ENOENT` terminator or extends with sparse holes.

## Dependencies
The file includes `ntfs.h`, `attrib.h`, and Linux overflow helpers. It relies on volume geometry, attribute record layout, NTFS logging, kernel allocation APIs, and runlist locking performed by callers.

## Integration Points
Attribute mapping code uses decompression to load non-resident attributes and build to persist mapping pairs. Cluster allocation and MFT extension code merge allocated runs and update mapping pairs. File operations that punch holes, insert ranges, collapse ranges, or compute compressed size depend on the range-edit helpers.

## Risks
Runlists are caller-synchronized; misuse without holding `runlist.lock` can corrupt mappings. Mapping-pairs parsing is security-sensitive because on-disk bytes can encode negative lengths, invalid LCNs, overflowed VCNs, or malformed terminators. Several edit helpers free input runlist buffers on success, so callers must not reuse old pointers. Negative LCN sentinel ordering must remain consistent with comparisons.

## Test/Build Signals
Build signals include overflow API availability and prototype consistency with `runlist.h`. Runtime tests should cover decompression of resident edge cases, sparse and compressed attributes, merge into holes, truncation growth/shrink, mapping-pairs round trips, delayed allocation markers, hole punch, insert range, collapse range, and malformed mapping-pairs rejection.
