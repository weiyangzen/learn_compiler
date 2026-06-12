# Research: sources/linux/io_uring/openclose.c

## Purpose
Implements io_uring operations for opening files, closing normal or fixed files, installing a fixed file as a normal descriptor, and creating pipes. It translates SQE fields into VFS open/close/pipe operations while preserving io_uring cleanup, async retry, and fixed-file-table semantics.

## Important APIs/Data Structures
`struct io_open`, `struct io_close`, `struct io_fixed_install`, and `struct io_pipe` are per-request command payloads stored in `io_kiocb`. Public entry points are `io_openat_prep`, `io_openat2_prep`, `io_openat2`, `io_close_prep`, `io_close`, `io_pipe_prep`, `io_pipe`, `io_install_fixed_fd_prep`, and `io_install_fixed_fd`. `__io_close_fixed` exposes fixed-file removal for other code.

## Control Flow
Open prep builds or copies `open_how`, delays pathname lookup, records `file_index`, and forces async for creation/truncation/tmpfile paths. Issue builds VFS open flags, allocates a normal fd or fixed slot, performs `do_file_open`, retries cached nonblocking lookup with `-EAGAIN`, and installs the file. Close prep rejects invalid SQE fields, then issue either removes a fixed slot or closes a normal fd under `files->file_lock`, punting if a blocking `flush` may be needed. Pipe issue creates two files, then installs them either into normal fds or fixed-file slots with rollback on copy/install failure.

## Dependencies
Depends on VFS helpers (`do_file_open`, `filp_close`, `create_pipe_files`, `receive_fd`), delayed filename helpers from the fs internals, fixed-file helpers from `filetable.h`/`rsrc.h`, and core request completion helpers from `io_uring.h`.

## Integration Points
Open operations feed BPF filter context via `io_openat_bpf_populate`. Fixed-file open, close, and pipe paths coordinate with the ring submit lock and registered file table. Results are returned through `io_req_set_res`; failures mark requests with `req_set_fail`.

## Risks
The main risks are fd leaks on partial pipe/open failure, incorrect cleanup of delayed filenames, races around fixed-file table mutation, and accidentally allowing io_uring files or close semantics that should be rejected. Nonblocking open/close paths must correctly return `-EAGAIN` when a blocking retry is required.

## Test/Build Signals
Build coverage should compile open/close/pipe op definitions and fixed-file helpers together. Runtime signals include openat/openat2 with fixed and normal fds, cached lookup retries, close of files with `flush`, pipe fixed-slot rollback on user-copy failure, and invalid SQE-field rejection returning `-EINVAL`/`-EBADF`.
