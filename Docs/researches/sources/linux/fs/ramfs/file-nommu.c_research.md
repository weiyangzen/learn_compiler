# Research: sources/linux/fs/ramfs/file-nommu.c

## Purpose
`file-nommu.c` supplies ramfs file operations for no-MMU systems, where shared mappings need physically contiguous backing pages and explicit mapping checks.

## Important APIs/data structures
The file defines `ramfs_file_operations`, `ramfs_file_inode_operations`, and exported-to-ramfs helper `ramfs_nommu_expand_for_mapping`. Important helpers include `ramfs_nommu_setattr`, `ramfs_nommu_resize`, `ramfs_nommu_get_unmapped_area`, `ramfs_nommu_mmap_prepare`, and `ramfs_mmap_capabilities`.

## Control flow
When a zero-length file is resized for mapping, `ramfs_nommu_resize` calls `ramfs_nommu_expand_for_mapping`, which allocates a high-order contiguous page block, splits it into pages, zeroes it, attaches pages to the inode mapping, and marks them dirty/uptodate so they remain resident. Shrinks call `nommu_shrink_inode_mappings` to reject truncation that would cut active shared mappings. `get_unmapped_area` verifies the requested range is within EOF and backed by physically adjacent folios, returning the direct address or `-ENOSYS`. `mmap_prepare` accepts only no-MMU shared VMA flags and installs generic file vm ops.

## Dependencies
It depends on no-MMU mapping APIs, page-cache insertion, folio batch iteration, page allocation, `inode_newsize_ok`, generic read/write/splice/seek helpers, and simple getattr.

## Integration points
The Makefile selects this file when `CONFIG_MMU` is disabled. `inode.c` installs these operation tables for ramfs regular files. The file preserves the same operation-symbol names as the MMU implementation.

## Risks
Contiguous allocation can fail or exceed `MAX_PAGE_ORDER`, making large shared mappings fragile. Error cleanup after partial page-cache insertion must avoid leaking pages. Physical adjacency checks are strict; sparse or reclaimed page-cache state can force fallback. Truncation must not invalidate active no-MMU mappings.

## Test/build signals
Build signal is no-MMU ramfs linkage. Runtime tests should cover truncate-from-zero shared mappings, large allocation failure, mmap address selection, shrink rejection with active mappings, read/write, and setattr timestamp behavior.
