# Research: sources/linux/fs/splice.c

## Purpose
Implements Linux VFS splice, vmsplice, tee, direct splice, and pipe-buffer helper logic. It moves or references pages through pipes to avoid unnecessary copies when transferring data between files, pipes, sockets, and user memory, while preserving VFS permission checks, pipe wakeups, file offsets, and notification semantics.

## Important APIs/data structures
- Exported helpers include `splice_to_pipe()`, `add_to_pipe()`, `copy_splice_read()`, `__splice_from_pipe()`, `iter_file_splice_write()`, `vfs_splice_read()`, `splice_direct_to_actor()`, `do_splice_direct()`, `splice_file_range()`, and `do_tee()`.
- Syscalls implemented are `vmsplice`, `splice`, and `tee`.
- Pipe buffer operations include `page_cache_pipe_buf_ops`, `default_pipe_buf_ops`, `nosteal_pipe_buf_ops`, and `user_page_pipe_buf_ops`.
- Core data structures are `struct pipe_inode_info`, `struct pipe_buffer`, `struct splice_pipe_desc`, `struct splice_desc`, `struct iov_iter`, `struct bio_vec`, and `struct kiocb`.

## Control flow
Pipe input helpers add pages to a pipe with `splice_to_pipe()` or `add_to_pipe()`, waking readers later through callers. `copy_splice_read()` is the fallback for O_DIRECT/DAX sources: allocate pages, issue `read_iter()` into a bvec iterator, and install the filled pages into the pipe.

Pipe output is organized around `splice_from_pipe_next()`, `splice_from_pipe_feed()`, and `__splice_from_pipe()`. These helpers wait for readable pipe buffers, confirm buffer validity, call an actor for each buffer, advance offsets and lengths, release consumed buffers, and wake writers when space is freed. `iter_file_splice_write()` batches pipe buffers into bvecs and writes them through `write_iter()`. `splice_to_socket()` performs a similar pipe-to-socket loop under `CONFIG_NET` using `MSG_SPLICE_PAGES`.

`do_splice()` dispatches among pipe-to-pipe, pipe-to-file, file-to-pipe, and invalid non-pipe cases. It validates modes and offsets, performs `rw_verify_area()`, starts file writes where required, updates file positions, and emits fsnotify access/modify events on success. `__do_splice()` handles user offset pointers and clears `FMODE_NOWAIT` on pipe files because splice can block on pipes.

Direct splice uses a per-task cached pipe in `splice_direct_to_actor()` to transfer between two non-pipe files, backing `do_splice_direct()` and `splice_file_range()`. `vmsplice_to_pipe()` pins/maps user pages into pipe buffers; `vmsplice_to_user()` copies pipe pages to a user iterator. `splice_pipe_to_pipe()` moves pipe buffers between pipes, while `link_pipe()` references buffers for `tee()` without copying.

## Dependencies
The file depends on VFS file operations, pipe internals, page cache and folio APIs, writeback, memory allocation, `iov_iter`, socket APIs under `CONFIG_NET`, fsnotify, syscall helpers, user copy helpers, and signal/waitqueue logic. It includes local `fs/internal.h`.

## Integration points
Filesystem and file operation implementations call exported splice helpers for `splice_read`, `splice_write`, sendfile, and copy-file-range support. Syscall entry points expose the behavior to user space. Socket integration uses `sock_sendmsg()` with splice page flags. Pipe internals supply locking, buffer ring management, wakeups, and buffer operation callbacks.

## Risks
Pipe locking and wakeup ordering are central; missing wakeups can deadlock writers/readers, while wrong double-lock ordering can ABBA-deadlock pipe-to-pipe and tee operations. Page stealing from page cache must wait for writeback and remove mappings safely to avoid filesystem corruption. Offset handling must reject pipe offsets and O_APPEND outputs in the correct cases. Direct splice must drain its per-task pipe on partial failures or leave stale buffers. `vmsplice` with gifted pages changes pipe-buffer stealing semantics and must clear gift/merge flags when duplicating buffers. Clearing `FMODE_NOWAIT` is necessary because splice operations can block despite pipe files advertising nonblocking iterator support.

## Test/build signals
Build signals include syscall definitions, exported symbols, `CONFIG_NET` socket splice compilation, pipe buffer operation signatures, and folio/page-cache API compatibility. Runtime coverage should include file-to-pipe, pipe-to-file, pipe-to-pipe, pipe-to-socket, direct file-to-file splice, copy-file-range fallback, vmsplice both directions, tee, nonblocking behavior, signal interruption, no-reader SIGPIPE/EPIPE paths, EOF handling with `splice_eof`, O_DIRECT/DAX fallback reads, page-cache invalidation races, offset pointer updates, and fsnotify emission.
