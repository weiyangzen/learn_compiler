# Research: sources/linux/fs/xfs/scrub/readdir.h

## Purpose
This header declares scrub directory walking and lookup helpers shared by parent, nlinks, orphanage, and repair code.

## Important APIs/Data Structures
`xchk_dirent_fn` is the callback signature for directory entry visits, receiving scrub context, directory inode, directory offset, name, inode number, and private data. The header declares `xchk_dir_walk`, `xchk_dir_lookup`, and `xchk_dir_trylock_for_pptrs`.

## Control Flow
The header has declarations only. Implementations in `readdir.c` dispatch by directory format, perform exact name lookup, and try safe lock acquisition for parent-pointer checks.

## Dependencies
It depends on XFS scrub, inode, directory offset, and name types. Callers must hold the locks required by the implementation.

## Integration Points
The callback-based walker lets nlinks count references, parent scrub verify forward links, and parent repair discover directory entries that should become parent pointers.

## Risks
Callbacks can stop traversal by returning errors, so callers must distinguish corruption, cancellation, and operational failure. Locking preconditions are not expressed in the type system.

## Test/Build Signals
Build coverage comes from all users of directory walking. Runtime signals are callback invocations and lookup return codes.
