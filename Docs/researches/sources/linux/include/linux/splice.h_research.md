# Research: sources/linux/include/linux/splice.h

## Purpose
This header declares the kernel splice, tee, and file-range copy interfaces used to move data through pipes and files with page-based buffering.

## Important APIs/Data Structures
Important flags are `SPLICE_F_MOVE`, `SPLICE_F_NONBLOCK`, `SPLICE_F_MORE`, `SPLICE_F_GIFT`, and `SPLICE_F_ALL`. Key structures are `splice_desc`, `partial_page`, and `splice_pipe_desc`. Core APIs include `splice_from_pipe()`, `__splice_from_pipe()`, `splice_to_pipe()`, `add_to_pipe()`, `vfs_splice_read()`, `splice_direct_to_actor()`, `do_splice()`, `do_splice_direct()`, `splice_file_range()`, `splice_copy_file_range()`, `do_tee()`, and `splice_to_socket()`.

## Control Flow
Callers fill a `splice_desc` or `splice_pipe_desc`, then splice helpers move or copy pipe buffers between file, pipe, socket, and actor callbacks. `splice_copy_file_range()` is an inline adapter around `splice_file_range()` with a fixed flag set.

## Dependencies
It depends on `file`, `pipe_inode_info`, `pipe_buffer`, `pipe_buf_operations`, `iov_iter`, page references, and VFS file-position handling.

## Integration Points
The header integrates VFS file operations, pipe internals, socket output, and copy-file-range implementation paths. Filesystems and special file drivers can participate by providing compatible read/write/splice behavior.

## Risks
Risks include incorrect pipe buffer lifetime handling, blocking behavior when `SPLICE_F_NONBLOCK` is requested, misusing `SPLICE_F_GIFT`, and losing file-position consistency around `loff_t` pointers.

## Test/Build Signals
Signals include splice/tee/copy-file-range syscall tests, pipe stress tests, nonblocking I/O behavior, socket splice coverage, and filesystem-specific copy/splice regression tests.
