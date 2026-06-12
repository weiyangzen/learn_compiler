# Research: sources/linux/fs/btrfs/props.c

## Purpose
This file implements Btrfs inode properties stored as `btrfs.*` xattrs. In this snapshot the property framework is generic, while the active property handler is `btrfs.compression`, which validates, applies, loads, and inherits per-inode compression policy.

## Important APIs/Data Structures
- `struct prop_handler` defines one property: xattr name, validation callback, apply callback, extraction callback, ignore callback, and inheritable flag.
- `prop_handlers_ht` is a hash table of property handlers keyed by `btrfs_name_hash()` of the xattr name.
- `btrfs_props_init()` registers all compiled-in property handlers.
- `btrfs_validate_prop()` checks name shape, known handler, and non-empty value validity.
- `btrfs_ignore_prop()` asks a validated handler whether the property should be skipped for a target inode.
- `btrfs_set_prop()` writes or removes the backing xattr, applies the in-memory inode state, rolls back the xattr on apply failure, and sets `BTRFS_INODE_HAS_PROPS`.
- `btrfs_load_inode_props()` scans xattr items for an inode and applies supported properties.
- `btrfs_inode_inherit_props()` copies inheritable properties from a parent inode to a new inode.
- The compression handler accepts valid compression names plus `no` and `none`, manipulates `BTRFS_INODE_COMPRESS`, `BTRFS_INODE_NOCOMPRESS`, and `inode->prop_compress`, and sets incompat bits for LZO/ZSTD.

## Control Flow
Initialization hashes each entry in `prop_handlers[]`. Validation looks up the handler by name and delegates non-empty values to the handler-specific validator.

Setting a property first resolves the handler. Empty values remove the xattr and reset in-memory state. Non-empty values write the xattr, then apply the property to the inode. If applying fails after the xattr write, the xattr is removed again to keep disk and memory state aligned.

Loading properties scans xattr items from the supplied path. `iterate_object_props()` walks matching `BTRFS_XATTR_ITEM_KEY` items for the inode objectid, filters names by the `btrfs.` xattr prefix, resolves handlers by the item hash bucket and exact name, copies the value, and calls the supplied iterator. `inode_prop_iterator()` applies the property and marks the inode as having properties on success.

Inheritance checks whether the parent has properties, then loops over inheritable handlers. It skips handlers that ignore the new inode, extracts the parent value, revalidates it for the new inode, reserves extra metadata for additional properties after the first, writes the xattr, applies it, and marks the child inode.

## Dependencies
This file depends on Linux xattr and hash-table helpers, Btrfs transaction handling, inode state, xattr operations, compression helpers, metadata reservation helpers, filesystem incompat-flag setters, accessor functions, superblock support, and directory-item xattr layout helpers.

## Integration Points
- Xattr ioctl/VFS paths can call validation, ignore, and set helpers before storing a Btrfs property.
- Inode load paths call `btrfs_load_inode_props()` after finding xattr items so in-memory compression flags match on-disk xattrs.
- File and directory creation paths call `btrfs_inode_inherit_props()` to propagate parent compression policy.
- Compression write paths consume `inode->prop_compress` and inode compression flags set by this file.
- Space reservation integrates with `btrfs_block_rsv_add()` and `btrfs_block_rsv_release()` when inheriting more than one property.

## Risks
- Handler registration is static; adding new properties requires correct hash registration and inheritance-space accounting beyond the current one-property assumption.
- `btrfs_ignore_prop()` asserts that callers already validated the property name.
- `iterate_object_props()` copies variable-length names and values from leaves; buffer sizing must account for names needing a terminating NUL while values are raw bytes.
- Compression validation depends on target inode type and compression support; inheriting invalid parent values is intentionally skipped.
- Setting LZO or ZSTD properties mutates filesystem incompat flags, which has persistent format implications.
- The apply-after-xattr-write sequence relies on rollback to avoid stale xattrs when in-memory state cannot be applied.

## Test/Build Signals
- Build signals include callback prototype consistency for all property handlers and access to xattr, compression, inode, and reservation helpers.
- Functional signals include accepting `btrfs.compression` values for supported compression algorithms, accepting `no`/`none`, rejecting unsupported values, and ignoring non-regular/non-directory targets.
- Load tests should verify xattr scanning applies existing properties and sets `BTRFS_INODE_HAS_PROPS`.
- Inheritance tests should verify directory-to-child propagation, metadata reservation behavior, and rollback on xattr/apply errors.
- Failure signals include `-EINVAL` for unknown/invalid properties, `-ENOMEM` during property scanning, and warnings when loading a property fails to apply.
