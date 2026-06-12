# Research: sources/linux/fs/xfs/xfs_verify_media.h

## Purpose
This header exposes the media verification ioctl implementation to the rest of XFS. It keeps the implementation detail in `xfs_verify_media.c` while providing a small declaration surface.

## Important APIs/data structures
The header forward-declares `struct xfs_verify_media` and declares `xfs_ioc_verify_media(struct file *file, struct xfs_verify_media __user *arg)`. The ioctl structure itself is defined elsewhere in the XFS ioctl-visible headers.

## Control flow
There is no executable control flow in the header. Consumers include the header, pass a file and user pointer into `xfs_ioc_verify_media`, and rely on the implementation to validate capabilities, copy the structure, perform verification I/O, and copy updated progress back to userspace.

## Dependencies
The header depends only on standard kernel type visibility for `struct file` and user pointers via the include chain of the including source. It avoids pulling in block, rmap, or health-monitoring dependencies.

## Integration points
The declaration is consumed by ioctl dispatch code that handles XFS user requests. The implementation bridges that dispatch layer to the media verification and reporting logic in `xfs_verify_media.c`.

## Risks
The main risk is interface drift: if the ioctl dispatcher, public ioctl structure, or implementation signature changes, this declaration must be updated in lockstep. Because the structure is forward-declared, type layout errors are caught only where the full definition is visible.

## Test/build signals
Build coverage should confirm ioctl dispatch compiles with this declaration. Runtime testing belongs to `xfs_verify_media.c`: valid/invalid ioctl payloads, device selection, progress copying, and media error reporting.
