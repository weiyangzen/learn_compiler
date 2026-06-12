# Research: sources/linux/mm/secretmem.c

## Purpose

`secretmem.c` implements the backing pseudo-filesystem and syscall support for `memfd_secret`. It creates file descriptors whose mmaped pages are locked, excluded from core dumps, unevictable, and removed from the kernel direct map while in use, reducing kernel-side accidental exposure of the page contents.

## Important APIs and Data Structures

- Public syscall: `memfd_secret`.
- Public predicates/objects: `secretmem_active()`, `vma_is_secretmem()`, and `secretmem_aops`.
- Fault path: `secretmem_fault()`.
- File and VMA operations: `secretmem_fops`, `secretmem_mmap_prepare()`, `secretmem_release()`, and `secretmem_vm_ops`.
- Inode/address-space operations: `secretmem_iops`, `secretmem_setattr()`, `secretmem_migrate_folio()`, and `secretmem_free_folio()`.
- Filesystem setup: `secretmem_fs`, `secretmem_init_fs_context()`, `secretmem_init()`, and global `secretmem_mnt`.
- State and flags: `secretmem_enable`, `secretmem_users`, `SECRETMEM_MODE_MASK`, and `SECRETMEM_FLAGS_MASK`.

## Control Flow

At boot, `secretmem_init()` checks whether secretmem is enabled and whether the architecture can manipulate the direct map. If so, it mounts the internal pseudo-filesystem.

`memfd_secret()` rejects unsupported configurations with `-ENOSYS`, validates flags against `O_CLOEXEC` and the local mask, then returns a new fd for `secretmem_file_create()`. File creation allocates a secure anonymous inode on the pseudo mount, creates a pseudo file with secretmem file operations, marks the mapping high-user and unevictable, installs inode and address-space operations, sets regular-file mode with size zero, and increments `secretmem_users`.

Mappings are prepared by `secretmem_mmap_prepare()`, which requires shared/mayshare mapping semantics, adds `VMA_LOCKED` and `VMA_DONTDUMP`, checks future mlock limits, and installs the secretmem fault handler. `secretmem_fault()` validates offset against inode size, locks the mapping invalidate path, finds or allocates a zeroed folio, removes the page from the direct map with `set_direct_map_invalid_noflush()`, adds it to the page cache, flushes the kernel TLB range for the direct-map alias, and returns the locked page to the fault path.

On folio free, `secretmem_free_folio()` restores the direct map and zeroes the folio contents. Migration is rejected with `-EBUSY`. Size changes through `secretmem_setattr()` are serialized by the invalidate lock and rejected once the inode already has a nonzero size.

## Dependencies

The file depends on memfd, pseudo filesystem helpers, anonymous secure inode creation, page cache, mlock checks, direct-map permission APIs, TLB flushing, mount infrastructure, syscall fd installation, and scheduler signal headers. It also depends on `can_set_direct_map()` for feature availability.

## Integration Points

Userspace integrates through `memfd_secret(2)`, then uses normal file sizing and mmap operations. Core MM integrates through `vma_is_secretmem()` and `secretmem_active()`. Page reclaim and migration see the mapping as unevictable and migration-busy. Core dump logic observes `VMA_DONTDUMP`; mlock accounting observes `VMA_LOCKED`.

## Risks

Direct-map manipulation is architecture-dependent and must be paired: allocation invalidates direct mapping, free restores it, and TLB flushing must cover stale aliases. The fault path must handle `filemap_add_folio()` races and restore direct-map state on failure. The mapping requires shared semantics and mlock allowance; missing these checks would weaken ABI or resource accounting. Migration is intentionally disabled because moving secret pages while preserving direct-map secrecy is unsafe here. The `secretmem_users` atomic is used both for activity reporting and a defensive negative check.

## Test and Build Signals

Build and runtime availability depend on `can_set_direct_map()` and the `secretmem_enable` module parameter. Tests should cover disabled mode returning `-ENOSYS`, invalid flags returning `-EINVAL`, successful fd creation with `O_CLOEXEC`, mmap rejection for non-shared mappings, mlock-limit failures, page faults allocating zeroed pages, truncation/size behavior, direct-map restoration on close/free, and migration attempts returning `-EBUSY`.
