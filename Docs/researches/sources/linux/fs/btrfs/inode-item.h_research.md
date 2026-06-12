# Research: sources/linux/fs/btrfs/inode-item.h

## Purpose

`inode-item.h` declares Btrfs inode item and inode reference helper APIs. It defines the truncate control contract, inode flag packing helpers, extended inode ref hash helper, and prototypes for inode ref insertion/deletion/lookup and inode item truncation.

## Important APIs/Data Structures

- `BTRFS_NEED_TRUNCATE_BLOCK` is a special positive return value indicating the caller must truncate the last block separately.
- `struct btrfs_truncate_control` carries inputs and outputs for `btrfs_truncate_inode_items()`: target inode, new size, inode number, minimum key type, skip-ref-update flag, clear-extent-range flag, and output fields for found extents, last size, and bytes to subtract.
- `btrfs_inode_combine_flags()` and `btrfs_inode_split_flags()` convert between the on-disk u64 inode item flags representation and the in-memory split `flags`/`ro_flags` representation.
- `btrfs_extref_hash()` computes the key offset for extended inode refs from parent objectid and name bytes using CRC32C.
- Public functions include `btrfs_truncate_inode_items()`, `btrfs_insert_inode_ref()`, `btrfs_del_inode_ref()`, `btrfs_insert_empty_inode()`, `btrfs_lookup_inode()`, `btrfs_lookup_inode_extref()`, `btrfs_find_name_in_backref()`, and `btrfs_find_name_in_ext_backref()`.

## Control Flow

Callers set up `struct btrfs_truncate_control` before truncation. The implementation reads input fields, removes or shrinks matching items, and fills output fields so callers can update inode accounting and decide whether additional block truncation is required.

Inode reference users call insert/delete helpers with a transaction, root, encrypted-name string, inode objectid, parent/ref objectid, and index. Lookup helpers can search already-read leaf payloads or perform tree searches for extended refs.

The flag helpers are pure inline conversion utilities used when moving inode flags between disk item and in-memory inode forms.

## Dependencies

The header includes `<linux/types.h>` and `<linux/crc32c.h>`. It forward declares fscrypt strings, extent buffers, transaction/root/path/key types, inode extrefs, Btrfs inode, and the truncate control struct. It depends on Btrfs on-disk item definitions for `struct btrfs_inode_ref` and related item accessors at implementation sites.

## Integration Points

- `inode-item.c` implements all declared functions and inline-helper consumers.
- Free-space cache inode creation and truncation use `btrfs_insert_empty_inode()` and `btrfs_truncate_inode_items()`.
- Directory operations and inode link management use inode ref insert/delete and lookup helpers.
- Root/inode lookup paths use `btrfs_lookup_inode()`.
- File truncate and inode eviction paths use `struct btrfs_truncate_control` to coordinate item deletion, extent range clearing, and delayed ref updates.

## Risks

- `btrfs_extref_hash()` can collide because it is a CRC32C-derived key offset; implementation must scan item contents for the exact parent/name pair.
- `BTRFS_NEED_TRUNCATE_BLOCK` is positive, unlike normal negative errno values, so callers must handle it explicitly.
- `clear_extent_range` requires `inode` to be non-NULL; the implementation asserts this contract.
- Flag packing assumes lower 32 bits are mutable flags and upper 32 bits are read-only flags. Misuse can silently move bits between categories.

## Test/Build Signals

- Build success validates forward declarations and the availability of CRC32C.
- Runtime tests should cover regular and extended inode refs, duplicate names, hash collisions, deletion from multi-ref items, inline extent truncation, and truncate control output fields.
- Callers should verify handling for `0`, negative errno, and `BTRFS_NEED_TRUNCATE_BLOCK` return values from truncation.
