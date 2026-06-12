# Research: sources/linux/fs/f2fs/node.h

## Purpose

`node.h` defines the in-memory node-manager data types and inline helpers used by F2FS node allocation, NAT addressing, node footer handling, node-type classification, and node mark manipulation.

## Important APIs/data structures

- NAT geometry macros include `START_NID()`, `NAT_BLOCK_OFFSET()`, `FREE_NID_PAGES`, `MAX_FREE_NIDS`, `MAX_RA_NODE`, and default memory/dirty-NAT thresholds.
- `struct node_info` is the canonical in-memory tuple of `nid`, owner `ino`, node block address, version, and state flags.
- `struct nat_entry` wraps `node_info` for NAT cache lists; accessor macros get/set nid, block address, owner inode, and version.
- NAT flags include checkpointed state, fsynced-inode state, last-fsync state, dirty state, and preallocation state.
- `struct nat_entry_set` groups dirty NAT entries by NAT block for checkpoint flushing.
- `struct free_nid` tracks free or preallocated node IDs in the free-NID radix/list cache.
- Inline helpers convert raw NAT entries, read/write NAT bitmaps, calculate current/next NAT block addresses, read node footer fields, fill/copy node footers, test roll-forward recoverability, classify direct versus indirect nodes, manipulate child NIDs, and set/read cold/fsync/dentry marks.

## Control flow

The header’s helpers are small but define important control decisions. NAT address selection uses the NAT bitmap to choose between paired NAT segments. `fill_node_footer_blkaddr()` stamps checkpoint version, optional CRC, and next block address into a node footer before writeout. `is_recoverable_dnode()` compares footer checkpoint version/CRC against the active checkpoint to decide whether roll-forward recovery should follow a node. `IS_DNODE()` interprets the encoded node offset to distinguish data-bearing direct nodes from indirect nodes. `set_nid()` waits for writeback, updates a child NID slot, and marks the node folio dirty.

## Dependencies

The header relies on F2FS on-disk structures such as `struct f2fs_nat_entry`, `struct f2fs_node`, `struct node_footer`, and `struct f2fs_checkpoint`; F2FS superblock state through `F2FS_SB`, `NM_I`, and checkpoint helpers; endian conversion APIs; folio helpers; and optional `CONFIG_F2FS_CHECK_FS` checksum/bitmap mirror checks.

## Integration points

`node.c` is the main consumer for NAT cache, free-NID, footer, and mark helpers. `recovery.c` uses footer accessors and `is_recoverable_dnode()` to walk roll-forward node chains. `namei.c` indirectly depends on these declarations through NID allocation and new-inode node creation. Writeback, checkpoint, and recovery all share the same footer mark definitions, so this header is a cross-module contract for fsync and dentry recoverability.

## Risks

- `copy_node_info()` intentionally does not copy flags; callers that expect dirty/checkpoint/fsync flags to transfer must set them explicitly.
- `nat_reset_flag()` establishes post-checkpoint assumptions; incorrect use before checkpoint completion would mislead recovery decisions.
- NAT bitmap helpers must update mirror bitmaps under `CONFIG_F2FS_CHECK_FS`; mismatch triggers a bug check.
- `set_nid()` blocks on writeback before modifying the folio and marks it dirty, so callers must hold appropriate references and locks.
- `IS_DNODE()` depends on encoded offset formulas; any change to node layout must update this logic and recovery assumptions together.

## Test/build signals

Compile coverage should include `CONFIG_F2FS_CHECK_FS` to validate mirrored NAT bitmap and inode checksum paths. Unit-style checks can validate NAT address toggling, raw/in-memory NAT conversion, node footer round trips, `is_recoverable_dnode()` behavior under CRC and no-CRC checkpoint flags, and `IS_DNODE()` classification across direct, indirect, double-indirect, and xattr offsets.
