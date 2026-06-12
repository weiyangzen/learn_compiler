# Research: sources/linux/fs/xfs/libxfs/xfs_dir2.h

## Purpose
Declares the shared XFS directory API, directory format enum, conversion helpers, block-offset arithmetic, buffer verifier exports, directory update hooks, and higher-level child update interfaces. It is the public header tying generic directory callers to dir2/dir3 format implementations.

## Important APIs/Data Structures
- `xfs_name_dot` and `xfs_name_dotdot` are exported canonical names.
- `xfs_dir2_samename` compares two `struct xfs_name` values by length and bytes.
- `enum xfs_dir2_fmt` enumerates shortform, block, leaf, node, and error formats.
- Public directory functions include startup/mount/unmount, init, create, lookup, remove, replace, can-enter, and args-based variants.
- Data helpers declared here manage free space, logging, free lookup, inode validation, and shrink.
- Buffer verifier exports include block, data, leaf, and free block buffer ops and header-check functions.
- Inline conversion helpers translate between directory byte offsets, data pointers, logical DBs, and DA block numbers using `xfs_da_geometry`.
- `struct xfs_dir_update_params`, `struct xfs_dir_hook`, and hook helpers support optional directory update notifications.
- `struct xfs_dir_update` and child update APIs package directory parent/name/child/parent-pointer state for create/add/remove/exchange/rename operations.

## Control Flow
This header provides inline arithmetic used throughout the directory implementation. Directory operations start with public APIs or args-based APIs, and format-specific code uses the conversion helpers to map on-disk dataptrs to byte offsets, block numbers, and buffer-relative offsets. Hook helpers provide an optional notifier path around higher-level directory mutations.

## Dependencies
- Includes `xfs_da_format.h` for on-disk directory structs and `xfs_da_btree.h` for geometry and args definitions.
- Forward-declares inode, mount, transaction, data block, leaf/free header, and parent pointer types.
- Hook-related declarations depend on notifier and XFS hook types when enabled by configuration.

## Integration Points
- Included by generic directory implementation, block/leaf/node/data helpers, and external code needing directory operations.
- Inline block conversion helpers are shared by mount geometry setup, bmap mapping, readdir, lookup, and format conversion code.
- Buffer ops are supplied to DA read helpers for metadata verification.
- Child update APIs integrate dirent operations with parent pointer and rename/link/unlink logic.

## Risks
- Conversion helpers assume geometry fields are initialized and powers of two; bad geometry corrupts logical-to-physical mapping.
- Directory tail pointer helpers compute addresses at the end of a block; wrong block sizes or counts cause out-of-bounds metadata access.
- Hook interfaces expose in-progress directory update context to optional clients, so call ordering must match actual dirent mutation semantics.
- Public APIs rely on callers holding correct inode locks and transactions even though the header cannot enforce that.

## Test/Build Signals
- Compile coverage across all dir2 implementation files validates prototypes and inline helper assumptions.
- Runtime signals include successful directory operations across all formats and readdir/lookup consistency.
- Metadata verifier and fuzz tests should exercise invalid offsets, block counts, magic values, and owner mismatches.
