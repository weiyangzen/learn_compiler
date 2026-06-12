# Research: sources/linux/fs/jffs2/nodelist.h

## Purpose
Defines the core JFFS2 in-memory node model, endian conversion macros, raw reference flags, inode cache states, allocation constants, fragment helpers, and cross-file function prototypes.

## Important APIs/data structures
- Endian conversion macros convert between CPU and JFFS2 on-flash integer/mode wrappers.
- `struct jffs2_raw_node_ref` is the compact per-raw-node reference with encoded low-bit state flags.
- `struct jffs2_inode_cache` is always resident per-inode metadata and raw node chain terminator.
- `struct jffs2_full_dnode`, `struct jffs2_tmp_dnode_info`, `struct jffs2_readinode_info`, `struct jffs2_full_dirent`, `struct jffs2_node_frag`, and `struct jffs2_eraseblock` define the major in-memory object graph.
- Macros define `REF_UNCHECKED`, `REF_OBSOLETE`, `REF_PRISTINE`, `REF_NORMAL`, inode states, allocation priorities, dirty thresholds, padding, and fragment traversal.
- Prototypes expose nodelist, node management, write, readinode, malloc, GC, read, scan, build, erase, and write-buffer functions.

## Control flow
The header provides inline traversal helpers such as `ref_next()`, `jffs2_raw_ref_to_ic()`, `frag_first()`, `frag_last()`, and device encoding. `ref_next()` walks packed refblocks and follows sentinel link nodes. `jffs2_raw_ref_to_ic()` follows `next_in_ino` until it reaches the chain terminator object. Compile-time endian selection determines how raw on-flash fields are encoded and decoded.

## Dependencies
- Includes Linux fs/types/JFFS2 headers and JFFS2 superblock, inode, xattr, ACL, summary, and OS abstraction headers.
- Pulls in `debug.h` at the end, making debug wrappers available to files that include nodelist.
- Optional OS path switches between eCos and Linux support headers.

## Integration points
- This is the central contract shared by nearly all files in this work item.
- Raw node refs connect flash locations, eraseblock accounting, inode caches, xattrs, and GC.
- Fragment and dirent structures bridge readinode/write paths with VFS-visible file and directory state.
- Function prototypes declare the boundaries to allocation, write, read, scan, erase, and GC modules.

## Risks
- Changing structure layout or flag encodings has wide blast radius across scan, readinode, write, GC, and erase.
- Low-bit flag encoding assumes aligned flash offsets and must remain consistent with all raw node writes.
- Some traversal macros assume non-NULL rb-tree next/prev results; callers must guard edge cases.
- Header breadth can hide circular dependencies and makes config-guard correctness important.

## Test/build signals
- Full JFFS2 builds with xattr, ACL, summary, write-buffer, and endian configuration variants are important.
- Runtime signals come from mount scan, read/write, truncate, GC, erase, and debug accounting checks.
- Compiler errors in many translation units are expected if a prototype or structure contract changes.
