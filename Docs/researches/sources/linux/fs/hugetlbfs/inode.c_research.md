# Research: sources/linux/fs/hugetlbfs/inode.c

## Purpose
This file implements hugetlbfs, a pseudo filesystem whose regular files are backed by hugetlb pages. It handles mount option parsing, superblock/inode lifecycle, hugepage reservations, mmap setup, read/fallocate/truncate/hole-punch behavior, internal mounts for SysV shared memory and memfd-like users, and filesystem registration.

## Important APIs/Data Structures
- `struct hugetlbfs_fs_context` stores mount-time hstate, size/min-size limits, inode limits, ownership, and mode.
- `hugetlbfs_file_operations` exposes `read_iter`, `mmap_prepare`, `get_unmapped_area`, `fallocate`, `llseek`, `fsync`, and `FOP_HUGE_PAGES`.
- `hugetlbfs_aops` rejects normal buffered write begin/end, marks dirty folios as no-op dirty, supports hugepage migration, and provides error removal.
- `hugetlbfs_inode_operations` and `hugetlbfs_dir_inode_operations` provide creation, symlink, tmpfile, setattr, and simple directory operations.
- `hugetlbfs_fill_super()` creates `struct hugetlbfs_sb_info`, optional hugepage subpool limits, superblock block size/magic/ops, and the root directory.
- `hugetlb_file_setup()` creates pseudo hugetlbfs files from internal long-term mounts for shared memory users.
- `remove_inode_hugepages()`, `hugetlb_vmtruncate()`, and `hugetlbfs_punch_hole()` implement page-cache removal, VMA unmapping, reserve-map updates, and hole punch semantics.

## Control Flow
Mount setup starts with `hugetlbfs_init_fs_context()`, which sets default uid/gid/mode, default hstate, and unlimited size/inode defaults. `hugetlbfs_parse_param()` parses `uid`, `gid`, `mode`, `nr_inodes`, `pagesize`, `size`, and `min_size`; `hugetlbfs_validate()` converts byte or percentage sizes into hugepage counts and rejects a minimum larger than maximum. `hugetlbfs_get_tree()` then calls `get_tree_nodev()` with `hugetlbfs_fill_super()`.

`hugetlbfs_fill_super()` allocates `hugetlbfs_sb_info`, initializes inode and subpool limits, optionally creates a `hugepage_subpool`, sets block size to the selected hugepage size, installs `hugetlbfs_ops`, disables dcache retention via `DCACHE_DONTCACHE`, and creates a root inode with `hugetlbfs_get_root()`. Inode allocation decrements `free_inodes` when limited; destroy increments it back. Regular and symlink inodes receive reservation maps, while directories do not.

`hugetlbfs_file_mmap_prepare()` marks the VMA as hugetlb/dontexpand, validates hugepage-aligned file offsets and overflow, reserves pages with `hugetlb_reserve_pages()`, grows `i_size` for writable mappings, and installs a success hook to allocate a per-VMA hugetlb lock while temporarily hiding the VMA from rmap. Reads walk hugepage indices, zero holes, copy mapped folios to the iterator, and avoid raw hwpoison subpages.

Truncation and punch-hole paths unmap file VMAs and remove huge folios under hugetlb fault mutexes. Truncate removes all pages beyond the new aligned size and then releases reservations for the truncated tail. Hole punch zeroes partial hugepage edges, unmaps full hugepages in the hole, removes full hugepages, and releases per-page reservations only for pages actually removed. `fallocate()` either delegates to punch hole or loops allocating, zeroing, marking uptodate, and inserting huge folios into the page cache.

Initialization creates the inode slab cache, registers the filesystem, mounts one internal hugetlbfs per supported hstate, and records those mounts in `hugetlbfs_vfsmount[]`. The default hstate internal mount is mandatory; other hstates are optional.

## Dependencies
The file depends heavily on the hugetlb subsystem (`struct hstate`, reservation maps, hugepage subpools, fault mutex table, VMA locks, hugepage allocation, hugepage page-cache insertion/removal, and migration helpers). It also uses VFS simple directory helpers, `fs_context`, memparse option parsing, mount namespaces, LSM/capability checks, ucounts shared-memory locking, tracepoints, folio batches, page cache APIs, and mmap/rmap infrastructure.

## Integration Points
Userspace integrates through the `hugetlbfs` filesystem type, mount options, `read`, `mmap`, `fallocate`, truncate/setattr, statfs, and `/proc/mounts` option display. Kernel subsystems integrate through `hugetlb_file_setup()` for `SHM_HUGETLB` and other internal hugepage-backed file users. MM fault paths rely on reservation maps and VMA locks initialized here, while unmap/truncate paths coordinate with mapping interval trees.

## Risks
Alignment is strict: mmap offsets, truncate sizes, and range calculations must match hugepage size or reservation accounting can become inconsistent. VMA locking and `i_mmap_rwsem` ordering are subtle; failed trylocks in unmap paths require retry with referenced `hugetlb_vma_lock` objects. Hole punch and truncate intentionally differ in reserve-map cleanup; mixing the semantics can leak or over-release reservations. Internal shared-memory creation has capability and group checks, plus obsolete mlock-limit fallback behavior. Error paths after `hugetlb_add_to_page_cache()` must restore reservations and drop folio references exactly once.

## Test/Build Signals
Build coverage requires `CONFIG_HUGETLBFS` and hugetlb support. Runtime signals include mounting with default and non-default `pagesize`, byte and percentage `size`/`min_size`, inode limits, statfs limit reporting, mmap alignment rejection, writable mmap size growth, reads across holes and hwpoisoned hugepages, truncate and hole punch with mapped VMAs, fallocate preallocation and `KEEP_SIZE`, seal enforcement for shrink/grow/write, migration when `CONFIG_MIGRATION` is enabled, and successful creation of internal hstate mounts during `fs_initcall`.
