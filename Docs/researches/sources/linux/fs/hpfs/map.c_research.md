# Research: sources/linux/fs/hpfs/map.c

## Purpose
This file maps HPFS on-disk metadata structures into memory and performs lightweight validation.

## Important APIs and Data Structures
It provides bitmap mapping (`hpfs_map_dnode_bitmap()`, `hpfs_map_bitmap()`, `hpfs_prefetch_bitmap()`, `hpfs_load_bitmap_directory()`), code-page loading (`hpfs_load_code_page()`), hotfix loading (`hpfs_load_hotfix_map()`), and typed structure mapping (`hpfs_map_fnode()`, `hpfs_map_anode()`, `hpfs_map_dnode()`, `hpfs_fnode_dno()`).

## Control Flow
Bitmap mapping validates bitmap indexes and pointers before mapping four sectors. Code-page loading reads the directory, chooses the first code page, copies its uppercase table, and synthesizes a lowercase table. Hotfix loading reads paired from/to sector arrays. Typed mappers check sector allocation when enabled, map the relevant sector(s), validate magic numbers and structural counters, and release buffers on validation failure.

## Dependencies
The file depends on buffer mapping helpers, allocation checks, HPFS on-disk layouts, code-page structures, hotfix metadata from the spare block, and HPFS error reporting.

## Integration Points
Allocation, directory, inode, EA, and file code use these mappers whenever they need bitmaps, fnodes, anodes, or dnodes. Superblock mount code outside this work item uses code-page, bitmap-directory, and hotfix loaders.

## Risks
Validation depth depends on the mount check level; lower check levels may accept corrupted structures that later code must survive. Dnode validation protects against malformed dirent lengths that could otherwise cause memory overrun or infinite loops. Code-page loading assumes the first code page is the active one.

## Test and Build Signals
Runtime signals include mounting volumes with valid code pages and hotfix maps, strict-check rejection of bad magic/counters/dirents, bitmap prefetch behavior, and successful fnode/anode/dnode mapping during normal file and directory operations.
