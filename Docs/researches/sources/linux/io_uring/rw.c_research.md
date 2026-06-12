# Research: sources/linux/io_uring/rw.c

## Purpose
Implements io_uring read/write operations, including scalar and vectored I/O, fixed buffers, registered iovec imports, multishot reads, buffered retry callbacks, completion handling, and IOPOLL/hybrid polling.

## Important APIs/Data Structures
`struct io_rw` stores a `kiocb`, address, length, and rw flags. `struct io_async_rw` from `rw.h` stores iterators, vectors, metadata, wait-page state, and partial-byte accounting. Public entry points include all `io_prep_*read*`/`io_prep_*write*` variants, `io_read`, `io_write`, fixed variants, `io_read_mshot`, `io_req_rw_complete`, `io_rw_fail`, `io_do_iopoll`, and `io_rw_cache_free`.

## Control Flow
Prep validates SQE fields, initializes async data, imports user or registered buffers, and records kiocb flags/metadata. Issue initializes the file and kiocb, applies NOWAIT/IOPOLL policy, verifies ranges, performs `read_iter`/`write_iter` or fallback loops, and maps results to inline completion, async queued completion, poll retry, or io-wq retry. Completion callbacks queue task_work or set IOPOLL completion state. Multishot reads require provided buffers and pollable files, post `IORING_CQE_F_MORE`, and stay armed until error/overflow. IOPOLL scans `ctx->iopoll_list`, calls driver poll methods, and flushes completed requests.

## Dependencies
Depends on VFS read/write APIs, block polling, fsnotify, buffer selection (`kbuf`), fixed resources (`rsrc`), async poll (`poll`), allocation caches, and io_uring completion/task-work helpers.

## Integration Points
Operation dispatch calls prep/issue pairs. `poll.c` reissues polled reads/writes. `rsrc.c` supplies registered buffers and iovec conversion. `tw.c` indirectly calls `io_req_rw_complete` for task_work completion.

## Risks
Partial I/O, iterator restore/save, current file position, NOWAIT retry, buffered wait-page callbacks, and metadata/direct-I/O constraints are all high-risk. Incorrect cleanup can leak selected buffers or registered-buffer refs. IOPOLL ordering relies on release/acquire around `iopoll_completed`.

## Test/Build Signals
Build signals include read/write op table linkage and block/iopoll callback types. Runtime signals include normal/vectored/fixed reads and writes, short read/write retry, O_NONBLOCK and RWF_NOWAIT behavior, selected buffers, multishot reads, metadata direct I/O rejection, and IOPOLL/hybrid IOPOLL completion.
