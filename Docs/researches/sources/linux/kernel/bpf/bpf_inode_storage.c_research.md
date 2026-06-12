# Research: sources/linux/kernel/bpf/bpf_inode_storage.c

## Purpose
`bpf_inode_storage.c` adapts generic BPF local storage for inode owners. It provides fd-keyed userspace map operations and BPF helper prototypes for storage attached to `struct inode`, mainly for BPF LSM use cases.

## Important APIs/Data Structures
- `DEFINE_BPF_STORAGE_CACHE(inode_cache)` tracks local-storage cache indices.
- `inode_storage_ptr()` finds the `struct bpf_storage_blob` for an inode and returns its storage pointer.
- Lookup/update/delete wrappers: `inode_storage_lookup()`, `bpf_fd_inode_storage_lookup_elem()`, `bpf_fd_inode_storage_update_elem()`, `inode_storage_delete()`, and `bpf_fd_inode_storage_delete_elem()`.
- Owner teardown: `bpf_inode_storage_free()`.
- BPF helpers: `bpf_inode_storage_get()` and `bpf_inode_storage_delete()`, with prototypes using the inode BTF ID.
- Map ops: `inode_storage_map_ops`.

## Control Flow
Userspace map operations use an integer file descriptor as key, resolve it through `CLASS(fd_raw, f)`, then operate on `file_inode(fd_file(f))`. Updates require that the inode has a valid storage pointer. BPF helper calls receive an inode pointer directly, optionally create storage on miss, and return a map value pointer or null. Inode teardown reads the storage pointer under non-migrating RCU and destroys attached local storage.

## Dependencies
- Generic local storage engine from `bpf_local_storage.c`.
- BPF LSM inode blob access through `bpf_inode()`.
- File descriptor helpers, inode APIs, BPF map core, BTF IDs, and RCU Tasks Trace cleanup.

## Integration Points
- Built by the Makefile under `CONFIG_BPF_LSM`.
- `inode_storage_map_ops` registers owner-storage callbacks for the generic storage layer.
- Helper prototypes expose inode storage to eligible BPF programs with `ARG_PTR_TO_BTF_ID_OR_NULL`.

## Risks
- Not all inodes have a BPF storage blob; callers must handle null storage pointers.
- Helpers assume the inode is refcounted and cannot be freed in the calling context.
- fd-keyed userspace operations can return `-EBADF` when the fd is invalid or the inode lacks storage support.

## Test/Build Signals
- Build with `CONFIG_BPF_LSM=y` and its Kconfig dependencies.
- Tests should cover fd lookup/update/delete, helper get/delete, create-on-miss, invalid fd, inode without storage blob, owner teardown, and inherited local-storage BTF validation.
