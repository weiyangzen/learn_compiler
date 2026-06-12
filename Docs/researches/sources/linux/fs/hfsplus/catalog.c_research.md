# Research: sources/linux/fs/hfsplus/catalog.c

## Purpose
Implements HFS+ catalog B-tree key comparison/building, catalog record construction, CNID lookup through thread records, create/delete, and rename.

## Important APIs/Data Structures
Exports case-fold and binary comparators, `hfsplus_cat_build_key()`, `hfsplus_cat_build_key_with_cnid()`, `hfsplus_cat_set_perms()`, `hfsplus_find_cat()`, `hfsplus_create_cat()`, `hfsplus_delete_cat()`, and `hfsplus_rename_cat()`. Uses `hfsplus_cat_entry`, folder/file/thread records, HFS+ Unicode strings, permissions, and HFSX folder-count flags.

## Control Flow
Create reserves tree space, inserts a CNID thread record, inserts the parent/name file or folder record, updates directory size/subfolder counts, and marks catalog tree plus directory dirty. Delete can derive the name from a thread record when `str` is null, removes resource fork extents for files, adjusts open readdir positions, removes the parent/name record and thread, updates directory metadata, and deletes attributes if present. Rename copies the old record to a new key, removes the old key, replaces the thread record, and marks affected inodes dirty.

## Dependencies
Uses HFS+ B-tree search/mutation, Unicode conversion/comparison, extent freeing, attribute deletion, inode dirty helpers, and superblock HFSX/casefold flags.

## Integration Points
Called by HFS+ directory operations, inode lookup/writeback code outside this subset, and mount root discovery. It is the main translator between VFS directory changes and catalog records.

## Risks
Create/rename/delete are multi-record operations with partial rollback only in some create paths. Attribute deletion errors during catalog deletion can affect cleanup semantics. Hardlink-specific record construction depends on hidden-directory metadata.

## Test/Build Signals
Signals include create, mkdir, unlink, rmdir, rename, hardlink catalog records, HFSX case-sensitive/casefold lookup, and xattr cleanup after deleting files with attributes.
