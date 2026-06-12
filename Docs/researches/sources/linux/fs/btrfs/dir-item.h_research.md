# Research: sources/linux/fs/btrfs/dir-item.h

## Purpose
This header declares Btrfs directory item and xattr item helpers. It provides the common interface for inserting, looking up, matching, deleting, and hashing names stored as Btrfs directory-like items.

## Important APIs and Data Structures
The header forward-declares `struct fscrypt_str`, `struct btrfs_key`, `struct btrfs_path`, `struct btrfs_inode`, `struct btrfs_root`, and `struct btrfs_trans_handle`. Public APIs include directory insertion and lookup, directory index lookup/search, xattr insertion/lookup, single-name deletion, packed-name matching, and inline `btrfs_name_hash()`.

## Control Flow
Callers build or receive names, compute lookup keys through `btrfs_name_hash()`, search using the lookup helpers with a `mod` mode for read, modification, or deletion, and delete entries through `btrfs_delete_one_dir_name()` once a matching item is found.

## Dependencies
The header depends on Linux integer types, CRC32C for name hashing, fscrypt name representation, and Btrfs btree/path structures declared elsewhere.

## Integration Points
Directory operations, xattr operations, readdir logic, delayed inode flushing, and log replay use this interface to interact with committed directory items. The hash helper defines the keying contract shared by insertion and lookup.

## Risks
The `mod` parameter controls COW and deletion search behavior; passing the wrong value can cause unwanted tree modifications or missing reservations. Name hashing alone is not unique, so callers must use the matching helpers to disambiguate packed collision entries.

## Test and Build Signals
Build signals include prototype drift against directory and xattr users. Runtime signals include successful create/unlink/rename/xattr operations, correct collision handling, and consistent lookup behavior for encrypted and non-encrypted names.
