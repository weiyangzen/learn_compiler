# Research: sources/linux/include/linux/pipe_fs_i.h

## Purpose
Defines Linux pipe internal state, pipe buffer operations, ring helpers, locking declarations, allocation APIs, accounting hooks, and fcntl/splice-facing pipe utilities.

## Important APIs/Data Structures
`struct pipe_buffer` records a page, offset, length, operations table, flags, and private data. `union pipe_index` exposes `head`, `tail`, and combined `head_tail`. `struct pipe_inode_info` stores locking, wait queues, ring counters, reader/writer counts, fasync hooks, buffer array, user accounting, and optional watch queue state. `struct pipe_buf_operations` defines `confirm`, `release`, `try_steal`, and `get`.

## Control Flow
Writers advance `head`, readers advance `tail`, and helpers compute occupancy with wrap-safe index subtraction. Buffer users confirm data before stealing, acquire references through `get`, and release buffers by clearing `buf->ops` before calling the release hook.

## Dependencies
The header assumes kernel core types such as pages, mutexes, wait queues, files, users, and watch queues are visible through including contexts.

## Integration Points
Used by `fs/pipe.c`, splice paths, notification pipes, fasync, epoll/poll behavior, pipe size fcntls, and per-user pipe buffer accounting.

## Risks
Ring size must be a power of two for `pipe_buf()` masking. `try_steal()` must only follow successful confirmation. Watch queue fields and loss flags are conditional on `CONFIG_WATCH_QUEUE`, so code must guard feature-specific access.

## Test/Build Signals
Build both watch-queue and non-watch-queue configurations. Runtime signals include pipe read/write correctness, splice behavior, F_SETPIPE_SZ/F_GETPIPE_SZ results, soft/hard accounting limits, and notification-pipe loss handling.
