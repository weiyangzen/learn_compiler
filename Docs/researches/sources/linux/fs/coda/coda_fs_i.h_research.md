# Research: sources/linux/fs/coda/coda_fs_i.h

## Purpose
This header defines Coda inode-private and file-private structures plus flags and cnode helper prototypes.

## Important APIs/Data Structures
- `struct coda_inode_info` embeds `struct inode` and stores the Coda fid, invalidation flags, mmap count, cached permission epoch, cached fsuid, cached permission mask, and spinlock.
- `struct coda_file_info` is per-open state: magic value, container file pointer, mmap count, and access-intent support flag.
- `CODA_MAGIC` validates file-private data.
- Flags `C_VATTR`, `C_FLUSH`, `C_DYING`, and `C_PURGE` mark stale or dying inode state.
- Prototypes cover cnode creation, lookup, control inode creation, file-private conversion, and fid replacement.

## Control Flow
Every Coda inode is represented by a `coda_inode_info`; VFS code reaches it through `ITOC()` from `coda_linux.h`. File open allocates `coda_file_info` and release frees it. Cache and revalidation paths update flags and cached permission fields under `c_lock`.

## Dependencies
The header depends on Linux list/spinlock/types and Coda protocol definitions from `<linux/coda.h>`. It forward-connects implementation in `cnode.c`, `file.c`, `cache.c`, and `dir.c`.

## Integration Points
`cnode.c` fills `c_fid` and initializes inode operation tables. `file.c` stores host container files in `coda_file_info`. `cache.c` uses permission fields. `dir.c` checks and clears invalidation flags during dentry and inode revalidation.

## Risks
The comments state that `c_fid` should be considered immutable except the special replacement path. `c_lock` must protect cache and flag fields. `cfi_magic` checks catch misuse, but stale `file->private_data` can still lead to BUGs through `coda_ftoc()`.

## Test/Build Signals
Build tests should ensure all Coda objects agree on structure fields. Runtime coverage should include permission cache updates, flag transitions, mmap count updates, open/release private data lifecycle, and fid replacement.
