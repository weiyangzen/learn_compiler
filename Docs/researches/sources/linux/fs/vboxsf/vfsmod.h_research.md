# Research: sources/linux/fs/vboxsf/vfsmod.h

## Purpose
`vfsmod.h` is the internal vboxsf module header. It defines shared driver data structures, convenience macros, cross-file operation-table declarations, and prototypes for helper and wrapper functions used by the vboxsf implementation.

## Important APIs/data structures
Key macros are `DIR_BUFFER_SIZE`, `VBOXSF_SBI(sb)`, and `VBOXSF_I(inode)`. Shared structs include `vboxsf_options`, `vboxsf_fs_context`, `vboxsf_sbi`, `vboxsf_inode`, `vboxsf_dir_info`, and `vboxsf_dir_buf`. The header declares VFS operation tables for directories, regular files, symlinks, dentries, and address-space operations, plus all cross-file utility and host-wrapper functions.

## Control flow
The header itself has no runtime control flow. It organizes how compiled objects call each other: `super.c` allocates `vboxsf_sbi` and `vboxsf_inode`, `utils.c` initializes inode operations, `dir.c` and `file.c` provide operation tables, and `vboxsf_wrappers.c` provides host-call implementations.

## Dependencies
It includes Linux backing-device and IDR headers and the local protocol header `shfl_hostintf.h`. Any source including it inherits the shared-folder protocol definitions and must be built in the same composite module to satisfy extern declarations.

## Integration points
This header is the local integration point among all vboxsf C files. It also defines the superblock and inode private layouts used by VFS callbacks through `s_fs_info` and container-of access to `struct inode`.

## Risks
Changing shared structs affects multiple files and can break lifetime or locking assumptions, especially `vboxsf_inode.handle_list_mutex`, `force_restat`, and the `idr` fields. The macros assume valid vboxsf superblocks/inodes; using them on unrelated objects would produce invalid casts. Prototype drift against implementation files would break the composite module build.

## Test/build signals
The primary signal is successful compilation of all vboxsf objects with no missing prototypes or unresolved externs. Runtime confidence comes indirectly through mount, lookup, file I/O, directory I/O, metadata changes, and unmount paths that exercise all shared structures.
