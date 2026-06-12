# Research: sources/linux/fs/ramfs/internal.h

## Purpose
`internal.h` is the private ramfs header that shares file-operation symbols between the inode implementation and the selected MMU/no-MMU file implementation.

## Important APIs/data structures
It declares `extern const struct inode_operations ramfs_file_inode_operations`. The associated `ramfs_file_operations` declaration is supplied through included ramfs headers rather than this file.

## Control flow
There is no executable control flow. `inode.c` includes the header so `ramfs_get_inode` can assign regular-file inode operations defined in `file-mmu.c` or `file-nommu.c`.

## Dependencies
It depends on VFS `struct inode_operations` being visible from included kernel headers in the including translation unit. It is guarded only by normal include discipline, not preprocessor include guards in this small file.

## Integration points
`inode.c`, `file-mmu.c`, and `file-nommu.c` include this header. The Makefile ensures exactly one file implementation provides the symbol.

## Risks
The header must stay aligned with symbols provided by both file implementations. Adding declarations here without updating both MMU and no-MMU files can break one build mode.

## Test/build signals
Build both `CONFIG_MMU=y` and no-MMU configurations to confirm the declaration resolves to the selected definition and that regular-file inode setup links successfully.
