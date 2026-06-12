# Research: sources/linux/include/linux/backing-file.h

## Purpose
This header defines common helpers for stackable filesystems and backing files. It lets an upper file operation delegate I/O to a real lower file while applying the correct credentials and post-I/O callbacks.

## Important APIs/Data Structures
The central structure is `struct backing_file_ctx`, which carries override credentials plus optional `accessed` and `end_write` callbacks. The exported APIs open backing regular files or tmpfiles and delegate read, write, splice read, splice write, and mmap operations: `backing_file_open()`, `backing_tmpfile_open()`, `backing_file_read_iter()`, `backing_file_write_iter()`, `backing_file_splice_read()`, `backing_file_splice_write()`, and `backing_file_mmap()`.

## Control Flow
Callers open the lower file with user-file context and real path information, then pass the backing file plus an I/O iterator or VMA into the helper. The helper implementation is expected to switch credentials, perform the delegated operation, and invoke the context callbacks where appropriate.

## Dependencies
It depends on `linux/file.h`, `linux/uio.h`, and `linux/fs.h` for file, path, iterator, kiocb, pipe, and VMA types.

## Integration Points
Stackable filesystems, overlay-style delegation, writeback-backed tmpfile implementations, splice paths, and mmap forwarding code integrate here.

## Risks
Risks include credential confusion, missed atime/write-end callbacks, recursive file operation paths, and mismatched flags between upper and lower files.

## Test/Build Signals
Build signals are missing type or prototype errors in filesystem users. Runtime signals include correct read/write/splice behavior under credential overrides, mmap delegation, and no leaked references from backing opens.
