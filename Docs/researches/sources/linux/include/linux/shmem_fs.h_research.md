# Research: sources/linux/include/linux/shmem_fs.h

## Purpose
`shmem_fs.h` declares tmpfs/shmem internal inode and superblock state, mount parameters, file setup helpers, folio/page retrieval APIs, swap accounting hooks, hugepage support hooks, quota limits, and mapping utilities. It is the kernel interface for in-memory file-backed storage used by tmpfs, shared anonymous mappings, and related VM paths.

## Important APIs/data structures
- `struct shmem_inode_info` extends `struct inode` with seals, shmem flags, allocation and swap accounting, directory offsets or shrink/swap lists, creation time, NUMA policy, xattrs, fallocate reservation endpoint, fs flags, eviction stopper, optional quota pointers, and embedded VFS inode.
- `struct shmem_sb_info` tracks tmpfs mount limits, used blocks, inode limits, free inode space, root mode/uid/gid, hugepage policy, inode numbering, default memory policy, shrinklist state, noswap behavior, and quota defaults.
- Flags include `SHMEM_F_NORESERVE`, `SHMEM_F_LOCKED`, and `SHMEM_F_MAPPING_FROZEN`, plus user-visible/modifiable/inherited FS flag masks.
- Setup and mapping APIs include `shmem_file_setup()`, `shmem_kernel_file_setup()`, `shmem_file_setup_with_mnt()`, `shmem_zero_setup()`, `shmem_get_unmapped_area()`, `shmem_mapping()`, and `shmem_file()`.
- Folio/page APIs include `shmem_get_folio()`, `shmem_read_folio_gfp()`, `shmem_read_mapping_page_gfp()`, and convenience wrappers.
- `enum sgp_type` controls allocation behavior for read, no-allocation, cache, write, and fallocate paths.

## Control flow
Mount setup uses `shmem_fs_parameters` and `shmem_init_fs_context()`. File and anonymous mapping setup creates shmem-backed files or VMAs. Page faults, reads, writes, and fallocate paths call `shmem_get_folio()` with an `sgp_type` that determines whether holes may allocate and whether writes may extend past `i_size`. Reclaim and swap paths use `shmem_writeout()`, `shmem_unuse()`, swap-usage helpers, and shrink lists. `shmem_freeze()` toggles internal mapping immutability while the inode lock is held.

## Dependencies
The header depends on file, swap, memory policy, pagemap, percpu counters, xattrs, fs parser, userfaultfd, and bit helpers. It references VFS, VM, folio, inode, address-space, quota, mempolicy, and mount structures.

## Integration points
Shmem integrates VFS/tmpfs, VM faults, swap, transparent hugepages, NUMA policy, quotas, xattrs, userfaultfd, and file sealing behavior. It also provides helpers for kernel subsystems needing anonymous file-backed memory.

## Risks
Accounting fields such as `alloced`, `swapped`, quotas, and `used_blocks` must remain consistent with folio lifecycle. `SHMEM_F_MAPPING_FROZEN` requires inode-lock discipline. Hugepage and fallocate interactions are subtle because reservations beyond EOF must be preserved. `shmem_mapping()` and `shmem_file()` compile to false without `CONFIG_SHMEM`, so callers must handle disabled support.

## Test/build signals
Build signals include `CONFIG_SHMEM`, `CONFIG_TRANSPARENT_HUGEPAGE`, and `CONFIG_TMPFS_QUOTA`. Runtime validation should cover tmpfs mount parsing, file setup, page fault/read/write allocation modes, swap out/in, fallocate beyond EOF, sealing/freezing interactions, hugepage eligibility, quota enforcement, xattrs, userfaultfd-backed faults, and disabled-configuration stubs.
