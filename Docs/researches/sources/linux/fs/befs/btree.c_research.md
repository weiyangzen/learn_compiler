# Research: sources/linux/fs/befs/btree.c

## Purpose
This file implements BeFS B+tree reading for directory indexes. It supports exact key lookup and ordered leaf traversal over B+trees stored inside BeFS datastreams.

## Important APIs/Data Structures
Public APIs are `befs_btree_find` and `befs_btree_read`. The central private structure is `struct befs_btree_node`, which stores a CPU-endian node header, a backing `buffer_head`, and a pointer to the on-disk node. It also uses `befs_btree_super`, `befs_btree_nodehead`, value arrays, key-length indexes, and `BEFS_BT_INVAL`.

## Control Flow
`befs_btree_find` reads the tree superblock, reads the root node, descends through interior nodes by binary-searching keys, follows overflow when needed, then searches the leaf for an exact match. `befs_btree_read` seeks to the first leaf, follows right sibling links until the requested ordinal key is reached, copies the key into the caller buffer, and returns its value. Helpers parse node memory layout: header, packed key data, aligned key-length index, and value array.

## Dependencies
It depends on `befs_read_datastream` for node I/O, endian conversion helpers, BeFS debug logging, kernel allocation, and string comparison.

## Integration Points
`linuxvfs.c` uses `befs_btree_find` for directory lookup and `befs_btree_read` for readdir. The B+tree code sits above `datastream.c` and below VFS directory operations.

## Risks
The implementation is specialized for string-key directory trees and does not support duplicate or non-string index keys. Corrupt node metadata can produce bad offsets into the block buffer; some validation exists for magic and buffer size, but node layout trust remains a risk. `befs_bt_get_key` boundary handling must stay aligned with `all_key_count`.

## Test/Build Signals
Runtime signals include lookup of existing and missing directory names, ordered readdir over multi-node directories, empty directory handling, and errors for bad tree magic or too-small key buffers. Build signals include matching declarations in `btree.h`.
