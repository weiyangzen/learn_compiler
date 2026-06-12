# Research: sources/linux/fs/btrfs/print-tree.c

## Purpose
This file implements Btrfs tree and leaf diagnostic printing. It converts root ids and item key types into readable names, prints selected on-disk item payloads, and optionally walks child blocks from an internal node to dump an entire tree.

## Important APIs/Data Structures
- `btrfs_root_name()` maps root objectids to stable textual names, with special formatting for tree relocation roots and numeric fallback for unknown ids.
- `btrfs_print_leaf()` prints a leaf header and iterates every item, dispatching by item key type to item-specific printers.
- `btrfs_print_tree()` prints an internal node or delegates to `btrfs_print_leaf()`, optionally following child block pointers recursively.
- `struct root_name_map` backs the root-id-to-name table.
- `KEY_TYPE_BUF_SIZE` bounds stack storage used by `key_type_string()`.
- Static payload printers handle chunks, device items, extent refs, UUID items, RAID stripe extents, inode items, directory items, inode refs/extrefs, checksums, file extents, root items, block groups, device extents, persistent/temporary items, and remap items.

## Control Flow
`btrfs_print_tree()` is the entry point for node dumps. It returns on a null extent buffer, prints leaves directly, or prints an internal node header plus each child pointer key. If `follow` is false, it stops after the node header. If `follow` is true, it builds a `btrfs_tree_parent_check` for each child, reads the child with `read_tree_block()`, validates the expected level, recursively prints it, and releases the extent buffer.

`btrfs_print_leaf()` prints the leaf header, then for each slot reads the key, formats the key type, emits item offset and size, and enters a switch on `key.type`. Most item cases only decode metadata fields; compound packed items such as dir items, inode refs, UUID arrays, and inline extent refs loop across the item payload.

Extent item printing validates the minimum item size, prints reference count/generation/flags, handles tree block info for tree-block extents, and then walks inline refs using `btrfs_extent_inline_ref_size()`. Unknown or malformed extent ref types stop decoding that extent item.

## Dependencies
The implementation depends on Btrfs message printing, ctree layout definitions, disk I/O, file item helpers, accessor helpers, tree-checker parent validation, volume/chunk structures, and RAID stripe tree structures. It also depends heavily on generated or inline accessors for little-endian on-disk fields.

## Integration Points
- Included by debugging, error-reporting, and developer diagnostics that need human-readable B-tree contents.
- `btrfs_root_name()` is a reusable helper for code that needs stable root labels.
- RAID stripe tree support is integrated through `BTRFS_RAID_STRIPE_KEY` and `print_raid_stripe_key()`.
- The recursive path in `btrfs_print_tree()` uses tree-checker parent metadata to make child reads match expected owner, generation, level, and first key.

## Risks
- This is diagnostic code but it still walks raw on-disk item payloads; bad item sizes or corrupt inline-ref lengths can otherwise make output misleading. Some checks exist, but most item-specific printers assume tree-checker validation already guarded gross corruption.
- Recursive `follow` dumps can be expensive and noisy on large trees.
- `BUG()` is used for impossible child-level mismatches after a read, so using recursive dumps on corrupt metadata can crash a debug path.
- Output depends on key-type tables staying synchronized with new Btrfs item types; unknown types still print but lack payload details.
- Pointer arithmetic over variable-length items must stay consistent with on-disk layout definitions.

## Test/Build Signals
- Build coverage is primarily compile-time: all accessor names, item structures, and key constants must match the rest of Btrfs.
- Runtime signals are kernel log output from `btrfs_print_leaf()` and `btrfs_print_tree()` under debug or error paths.
- Corruption-handling signals include warnings for illegal UUID item sizes, errors for too-small extent items, alignment notes for shared refs, and skipped child reads when `read_tree_block()` returns an error.
- RAID stripe tree coverage should show `stride` lines for `BTRFS_RAID_STRIPE_KEY` items.
