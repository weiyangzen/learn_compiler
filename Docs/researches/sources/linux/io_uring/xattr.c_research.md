# Research: sources/linux/io_uring/xattr.c

## Purpose
Implements io_uring extended attribute operations for file/path getxattr and setxattr variants.

## Important APIs/Data Structures
`struct io_xattr` stores optional file, `kernel_xattr_ctx`, and delayed filename. Public APIs are `io_xattr_cleanup`, `io_fgetxattr_prep`, `io_getxattr_prep`, `io_fgetxattr`, `io_getxattr`, `io_setxattr_prep`, `io_fsetxattr_prep`, `io_fsetxattr`, and `io_setxattr`.

## Control Flow
Get prep imports the xattr name, captures user value pointer/size, rejects unsupported flags, marks cleanup, and forces async. Path get additionally imports a delayed filename. Set prep imports name and value into kernel memory, records flags, optionally imports path, and forces async. Issue calls file-based or path-based VFS xattr helpers, then `io_xattr_finish` clears cleanup, frees name/value/path state, and completes.

## Dependencies
Depends on Linux xattr helpers, delayed filename helpers from fs internals, memory allocation/freeing, and core io_uring completion.

## Integration Points
Operation dispatch wires four xattr opcodes to prep/issue plus cleanup. File variants use `req->file`; path variants use delayed filename state.

## Risks
User name/value import and cleanup are the main risk. Setxattr copies values into kernel memory, so size limits and allocation failures must be handled. Cleanup must be safe after partial prep failure and after normal completion.

## Test/Build Signals
Build validates xattr helper signatures. Runtime signals include fget/get/fset/set xattr, invalid flags, bad user pointers, path cleanup on cancellation, and large value allocation failure.
