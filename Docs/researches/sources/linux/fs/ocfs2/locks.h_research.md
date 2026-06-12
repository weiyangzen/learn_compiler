# Research: sources/linux/fs/ocfs2/locks.h

## Purpose
Declares OCFS2 userspace file locking entry points for flock and POSIX lock operations.

## Important APIs/data structures
- `ocfs2_flock()` is the BSD flock entry point.
- `ocfs2_lock()` is the POSIX byte-range lock entry point.
- Both functions operate on `struct file`, command integers, and `struct file_lock`.

## Control flow
This header has no runtime control flow. It provides the prototypes consumed by file operation tables and implemented by `locks.c`.

## Dependencies
The declarations depend on kernel file and file-lock types supplied by including files.

## Integration points
Included by OCFS2 file-operation setup and by the lock implementation. It connects VFS lock callbacks to OCFS2 cluster lock/plock behavior.

## Risks
Prototype changes in the VFS locking API must be reflected here and in operation table assignments. Confusing flock and POSIX flags is handled in implementation, but callers must dispatch to the correct function.

## Test/build signals
Compile OCFS2 file operations with lock callbacks enabled. Runtime validation comes from flock and POSIX lock tests on local and clustered mounts.
