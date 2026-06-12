# Research: sources/linux/fs/hfsplus/attributes.c

## Purpose
Implements HFS+ attributes B-tree support for extended attributes, limited to inline data records.

## Important APIs/Data Structures
Exports cache lifecycle `hfsplus_create_attr_tree_cache()`/`hfsplus_destroy_attr_tree_cache()`, key comparison/building, entry allocation/free, find/existence checks, create/delete/delete-all/replace operations. Uses `hfsplus_attr_entry`, `hfsplus_attr_key`, inline/fork/extents attribute record types, and the HFS+ attribute B-tree.

## Control Flow
Create allocates a cached attribute entry, initializes a find context, reserves B-tree space, builds a CNID/name key, builds an inline data record, ensures no existing record, inserts it, and marks attr tree plus inode dirty. Delete finds a key, validates the record belongs to the CNID and is inline, copies the key defensively, removes the record, and marks dirty. Delete-all repeatedly finds the first record by CNID and removes it. Replace deletes then recreates under one find context.

## Dependencies
Uses HFS+ B-tree search/mutation helpers, Unicode conversion `hfsplus_asc2uni()`, string comparison, inode dirty helpers, and `HFSPLUS_SB(sb)->attr_tree`.

## Integration Points
Called by HFS+ xattr handlers and by catalog deletion to remove all attributes for deleted files/folders. The attribute tree is opened by HFS+ superblock logic outside this subset.

## Risks
Only inline attributes are supported; fork-data and extents attribute records return unsupported on delete and are not created. Delete-all returns `-ENODATA` when finished, which callers must interpret carefully. Replacing is not atomic across delete/create failure.

## Test/Build Signals
Signals include xattr create/get/exist/delete/replace flows on HFS+ volumes with an attributes file, maximum inline size rejection with `-E2BIG`, and fsck-clean attr tree after delete-all.
