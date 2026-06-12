# Research: sources/linux/fs/ntfs3/run.c

## Purpose
`run.c` implements NTFS3 run-list management. A run list maps virtual cluster numbers to logical cluster numbers or sparse regions. The file also packs/unpacks NTFS mapping-pair byte streams used by nonresident attributes.

## Important APIs/Data Structures
- Internal `struct ntfs_run` stores `{ vcn, len, lcn }`.
- `run_lookup()` and `run_lookup_entry()` find mappings by VCN.
- `run_add_entry()` inserts or overwrites mappings, splits conflicting regions, grows the backing array, and consolidates adjacent runs.
- `run_truncate()`, `run_truncate_head()`, `run_truncate_around()`, `run_remove_range()`, `run_collapse_range()`, `run_insert_range()`, and `run_insert_range_da()` support file size changes and fallocate-style range operations.
- `run_pack()` encodes mappings into NTFS mapping pairs.
- `run_unpack()` decodes mapping pairs with overflow, boundary, sparse, and volume-range checks.
- `run_unpack_ex()` adds allocation-bitmap consistency checking when `NTFS3_CHECK_FREE_CLST` is enabled.
- `run_clone()`, `run_len()`, and `run_get_max_vcn()` provide utility operations.

## Control Flow
Most mutations start with binary lookup, then either update an existing run, insert a new one, or split existing mappings. Consolidation merges adjacent compatible runs and removes overlaps. Packing first verifies that the requested VCN span is fully mapped, then writes length and relative-LCN fields into a compact byte sequence. Unpacking walks mapping-pair headers, reconstructs signed LCN deltas, rejects malformed sizes and overflows, and optionally adds decoded mappings into a `runs_tree` or deallocates clusters.

## Dependencies
The file uses kernel allocation, block/log2, overflow helpers, and local NTFS headers. It calls allocation-bitmap functions such as `wnd_is_used()`, `wnd_set_used_safe()`, `wnd_zone_set()`, `ntfs_refresh_zone()`, and cluster-freeing helper `mark_as_free_ex()` through declarations in `ntfs_fs.h`.

## Integration Points
- Nonresident attribute code uses these functions to load, update, and serialize data mappings.
- `record.c` uses `run_pack()` when fitting mapping pairs back into an MFT record.
- Mount and metadata loading use `run_unpack_ex()` to validate special files against the volume bitmap.
- Allocation and deallocation paths use `RUN_DEALLOCATE` and sparse markers to free or represent storage.

## Risks
- Fragmented files can grow run arrays; the code warns above `NTFS3_RUN_MAX_BYTES` for non-MFT use but still needs memory-pressure handling.
- Mapping-pair parsing handles signed deltas and sparse runs; endian and sign-extension mistakes would corrupt file layout.
- Range insertion/collapse/removal must preserve VCN ordering and LCN continuity.
- Bitmap checking in `run_unpack_ex()` can mark the volume dirty and modify bitmap state, so error and replay paths are sensitive.
- 32-bit cluster builds must reject mappings exceeding 32-bit cluster space.

## Test/Build Signals
- Unit-style tests should cover overlapping insertion, sparse/real transitions, split and merge behavior, truncation, clone, and range removal.
- Filesystem tests should cover sparse files, hole punching, collapse/insert range, highly fragmented files, and MFT mappings.
- Fuzzing mapping-pair buffers should trigger `-EINVAL` without memory errors.
- Build and runtime coverage under `NTFS3_CHECK_FREE_CLST` is important because it changes unpack validation.
