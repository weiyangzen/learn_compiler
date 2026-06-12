# Research: sources/linux/fs/btrfs/tree-checker.h

## Purpose

This header defines the public interface and status model for Btrfs tree block checking. It declares the parent-context structure used to verify tree blocks, the detailed tree block status enum, valid block group flag mask, and validation functions implemented in `tree-checker.c`.

## Important APIs/Data Structures

- `struct btrfs_tree_parent_check` carries expected parent context for a tree block: owner root, expected transaction id, optional first key, first-key presence flag, and expected level.
- `enum btrfs_tree_block_status` enumerates clean blocks and specific invalid states such as bad item count, bad parent key, bad key order, invalid level, invalid free space, invalid offsets, invalid block pointer, invalid item, invalid owner, and missing written flag.
- `BTRFS_BLOCK_GROUP_VALID` defines the allowed block group flag mask used by chunk/block-group validation.
- `__btrfs_check_leaf()` and `__btrfs_check_node()` expose detailed status-returning validators.
- `btrfs_check_leaf()`, `btrfs_check_node()`, `btrfs_check_chunk_valid()`, `btrfs_check_eb_owner()`, and `btrfs_verify_level_key()` are the public checker APIs for kernel callers.

## Control Flow

- Callers that need detailed classification can call `__btrfs_check_leaf()` or `__btrfs_check_node()` and inspect `enum btrfs_tree_block_status`.
- Normal kernel call sites can call `btrfs_check_leaf()` or `btrfs_check_node()` and receive 0 or `-EUCLEAN`.
- Chunk consumers can call `btrfs_check_chunk_valid()` with a filesystem context, optional leaf, chunk pointer, logical address, and sectorsize.
- Tree block read paths can build `struct btrfs_tree_parent_check` and pass it to `btrfs_verify_level_key()` to validate expected level and optional first key after a block is read.
- Ownership checks call `btrfs_check_eb_owner()` with an expected root owner, where zero can intentionally skip owner validation.

## Dependencies

- The header includes Linux integer types and the UAPI Btrfs tree definitions for key and block group constants.
- It forward-declares `struct extent_buffer`, `struct btrfs_fs_info`, `struct btrfs_chunk`, and `struct btrfs_key`.
- It depends on on-disk Btrfs constants such as block group type/profile/remap masks and tree key structures.
- Implementations are provided by `tree-checker.c`.

## Integration Points

- Metadata read and verification paths use these declarations to validate leaves, nodes, owner identity, and parent key/level expectations.
- The status enum is exported in detail because btrfs-progs also wants the symbolic tree block status values.
- `btrfs_check_chunk_valid()` bridges superblock system chunk validation and chunk tree item validation.
- The parent-check structure allows callers that know parent context to pass stronger validation data without embedding tree-checker internals.

## Risks

- Adding or changing `enum btrfs_tree_block_status` values affects consumers that classify checker failures.
- `struct btrfs_tree_parent_check` fields have explicit skip semantics for zero owner/transid and `has_first_key == false`; callers must not accidentally skip checks they can provide.
- The valid block group mask must track feature additions such as remap support, or valid new flags may be rejected by implementation code.
- The header exposes both detailed and errno-style APIs; call sites should choose intentionally based on whether they need status classification.

## Test/Build Signals

- Build signal: callers across Btrfs and btrfs-progs-facing code must compile against this header when checker prototypes or status values change.
- Runtime signal: valid metadata should produce `BTRFS_TREE_BLOCK_CLEAN` or 0, while corruption should classify into a specific status or `-EUCLEAN`.
- Integration signal: parent read paths should populate `btrfs_tree_parent_check.level` and `has_first_key` consistently with their known parent context.
- Failure signal: owner, level, first-key, chunk, or leaf/node validation failures indicate either real metadata corruption or a mismatch between caller expectations and checker contract.
