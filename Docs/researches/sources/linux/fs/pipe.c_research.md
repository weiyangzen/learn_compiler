# Research: sources/linux/fs/pipe.c

## Purpose
`pipe.c` implements Linux anonymous pipes, FIFO file operations, the internal `pipefs` pseudo filesystem, pipe capacity accounting, and pipe-related syscalls/fcntl/ioctl handling. It is the core implementation behind `pipe()`, `pipe2()`, FIFO open/read/write behavior, splice-compatible pipe buffers, and the `/proc/sys/fs/pipe-*` sysctls.

## Important APIs/Data Structures
Important exported or externally consumed APIs include `pipe_lock()`, `pipe_unlock()`, `pipe_double_lock()`, `generic_pipe_buf_try_steal()`, `generic_pipe_buf_get()`, `generic_pipe_buf_release()`, `alloc_pipe_info()`, `free_pipe_info()`, `create_pipe_files()`, `do_pipe_flags()`, `pipe_wait_readable()`, `pipe_wait_writable()`, `round_pipe_size()`, `pipe_resize_ring()`, `get_pipe_info()`, and `pipe_fcntl()`. The central data structure is `struct pipe_inode_info`, which owns the pipe mutex, wait queues, ring-buffer indexes, reader/writer counters, per-user accounting, and `struct pipe_buffer` array. `anon_pipe_buf_ops`, `pipefifo_fops`, and `pipeanon_fops` bind the implementation into VFS.

## Control Flow
Anonymous pipe creation flows through `do_pipe2()` or `do_pipe_flags()`, into `__do_pipe_flags()`, then `create_pipe_files()`, which allocates a pipe inode via `get_pipe_inode()`, creates read/write `struct file` objects, and installs wait-capable file modes. Reads use `anon_pipe_read()`: lock the pipe, consume buffers from the ring, copy page data to the iterator, release drained buffers with `pipe_update_tail()`, and sleep on `rd_wait` when empty and writers remain. Writes use `anon_pipe_write()`: lock the pipe, reject notification pipes, optionally merge into the previous buffer, allocate pages for new buffers, and sleep on `wr_wait` when full. FIFO open uses `fifo_open()` to implement blocking partner discovery and `O_NONBLOCK` rules.

## Dependencies
The file depends heavily on VFS file/inode operations, wait queues, `iov_iter`, page allocation, memcg accounting, fasync/SIGIO, audit fd-pair reporting, sysctl registration, pseudo filesystems, and optional `CONFIG_WATCH_QUEUE`. It also uses capability checks (`CAP_SYS_RESOURCE`, `CAP_SYS_ADMIN`) for pipe buffer limits.

## Integration Points
`pipefifo_fops` is used by FIFO inodes, while `pipeanon_fops` backs anonymous pipe files. `pipefs` is registered at init and mounted internally with `kern_mount()`, giving pipe dentries stable `pipe:[ino]` names for path rendering. `pipe_fcntl()` handles `F_SETPIPE_SZ` and `F_GETPIPE_SZ`; `pipe_ioctl()` handles `FIONREAD` and optional watch-queue commands. Sysctls under `fs` expose `pipe-max-size`, `pipe-user-pages-hard`, and `pipe-user-pages-soft`.

## Risks
The high-risk areas are concurrency and lifetime rules around the ring buffer. `head` and `tail` are intentionally unmasked counters, and watch queues require extra spinlock protection in `pipe_update_tail()` because notifications may be posted without the pipe mutex. Blocking behavior depends on exact wakeup rules for readers/writers, so small changes can regress jobserver-style semaphore use, nonblocking semantics, SIGPIPE delivery, or epoll readiness. Capacity changes must preserve in-flight buffers and correctly revert per-user accounting on failure.

## Test/Build Signals
Build coverage comes from core VFS, syscall, and proc/sysctl configurations, with `CONFIG_SYSCTL` and `CONFIG_WATCH_QUEUE` adding optional paths. Runtime signals include successful `pipe()`, `pipe2()` with allowed flags, FIFO blocking/nonblocking open behavior, `FIONREAD`, `F_SETPIPE_SZ`/`F_GETPIPE_SZ`, epoll/poll readiness, SIGPIPE on writer without readers, and pipe buffer limit enforcement for unprivileged users.
