# Research: sources/linux/drivers/md/dm-cache-metadata.c

## Purpose
`dm-cache-metadata.c` manages persistent metadata for the dm-cache target. It formats or opens the metadata device, validates and writes the superblock, stores cache-block to origin-block mappings, tracks dirty and discard state, persists policy hints and statistics, handles transactions, and supports abort/reopen after transaction failure.

## Important APIs and Data Structures
The public API includes `dm_cache_metadata_open`, `dm_cache_metadata_close`, `dm_cache_resize`, `dm_cache_discard_bitset_resize`, `dm_cache_load_discards`, `dm_cache_set_discard`, `dm_cache_insert_mapping`, `dm_cache_remove_mapping`, `dm_cache_load_mappings`, `dm_cache_set_dirty_bits`, stats get/set functions, `dm_cache_commit`, metadata space queries, hint writing, read-only/read-write transitions, needs-check accessors, abort, and clean-open query.

`struct cache_disk_superblock` is the on-disk superblock with checksum, flags, magic, version, roots for mapping/hint/discard/dirty structures, block sizes, cache size, feature flags, stats, and policy identity. `struct dm_cache_metadata` is the in-memory handle containing refcounting, block manager, transaction manager, space map, array/bitset descriptors, root lock, current roots, cache sizing, policy hint state, stats, failure state, and large cursors used during loading. Mapping array values pack an origin block in the high 48 bits and flags in the low 16 bits.

## Control Flow
Open goes through a per-block-device table to reuse metadata handles. A new handle creates a block manager, detects an all-zero superblock, formats if allowed, or opens existing transaction metadata. It then begins a transaction while clearing the clean-shutdown bit. Formatting creates empty mapping, discard, and version-2 dirty bitset roots and writes an initial superblock.

Mutating operations take `root_lock` for write and refuse work if metadata is failed or read-only. Resizing checks that blocks being removed are unmapped or clean, then resizes the mapping array and version-2 dirty bitset. Mapping insert/remove update the dm-array and set `changed`. Loading mappings walks array cursors and optional hint/dirty cursors, reporting each valid mapping through a callback. Commit flushes dirty/discard roots, pre-commits the transaction manager, saves the space-map root, updates the superblock, commits, and starts the next transaction.

## Dependencies
This file depends on Device Mapper persistent-data components: `dm-array`, `dm-bitset`, `dm-space-map`, `dm-space-map-disk`, `dm-space-map-metadata`, `dm-transaction-manager`, and `dm-block-manager`. It also depends on `dm-cache-policy-internal.h` for policy names, versions, hint sizes, and hint callbacks, and on Linux block-device, refcount, endian, semaphore, and logging facilities.

## Integration Points
The dm-cache target uses this module to recover mappings into a policy, persist dirty state before commit, save policy hints, and query clean-shutdown status. Cache policies integrate through `dm_cache_policy_get_name`, `dm_cache_policy_get_version`, `dm_cache_policy_get_hint_size`, and `policy_get_hint`. The block manager underneath typically uses dm-bufio for cached metadata I/O.

## Risks
Version differences are central: metadata v1 stores dirty state in mapping flags, while v2 stores it in a separate bitset. A crash with an uncleared clean-shutdown bit affects how dirty and discard data are trusted during load. Abort has careful lock ordering to avoid block-manager shrinker deadlocks; failure leaves only close permissible. Resize can fail if shrinking would drop dirty blocks. Feature-flag masks currently support no optional features, so unknown bits reject access. Hint validity depends on policy identity and clean shutdown.

## Test and Build Signals
Build signals include persistent-data API compatibility, endian-safe packed superblock access, and `BUILD_BUG_ON` keeping the superblock within one sector. Runtime tests should cover format/open/reopen, checksum and magic validation, clean-vs-unclean open behavior, v1 and v2 dirty paths, mapping insert/remove/load, discard resize/load/set, cache shrink refusal for dirty blocks, commit and transaction restart, policy hint write/load compatibility, needs-check persistence, read-only refusal of writes, and abort recovery/fail-io behavior.
