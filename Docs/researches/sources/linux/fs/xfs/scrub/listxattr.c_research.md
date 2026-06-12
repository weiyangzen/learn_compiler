# Research: sources/linux/fs/xfs/scrub/listxattr.c

## Purpose
`listxattr.c` provides a no-restart xattr walker for scrub code. It calls a callback for each extended attribute in shortform, leaf, or node-format attr forks and detects loops in attr dabtrees.

## Important APIs/Data Structures
The public entry point is `xchk_xattr_walk`. Internal walkers handle shortform entries, leaf entries, leaf-format forks, finding the leftmost node-format leaf, and iterating leaf sibling chains. `xdab_bitmap` tracks visited dablocks.

## Control Flow
The caller must hold the inode ILOCK. If the inode has no attributes, the walk ends. Shortform forks are walked in memory. Non-local forks load attr extents; leaf forks read block zero and walk entries. Node forks descend to the leftmost leaf with level checks and a seen-block bitmap, then follow right sibling pointers, invoking an optional per-leaf callback between leaves.

## Dependencies
This file depends on XFS attr leaf/node format helpers, attr fork extent loading, scrub dablock bitmaps, transactions for buffer reads, and callback typedefs from `listxattr.h`.

## Integration Points
Scrubbers that need to inspect every xattr, such as parent pointer or xattr validation code, can use this common walker instead of duplicating format traversal.

## Risks
The walker assumes no validation restarts and no concurrent attr structure changes beyond caller locking. Bad magic, invalid headers, empty internal nodes, level mismatches, or sibling loops return `-EFSCORRUPTED`.

## Test/Build Signals
Tests should cover empty attrs, shortform attrs, local and remote leaf entries, node-format multi-leaf chains, loop detection, bad header/magic errors, and callback error propagation.
