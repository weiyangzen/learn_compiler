# Research: sources/linux/io_uring/fdinfo.c

## Purpose
`fdinfo.c` renders diagnostic state for an io_uring file under proc fdinfo.

## Important APIs/Data Structures
The public entry is `io_uring_show_fdinfo()`. `__io_uring_show_fdinfo()` prints SQ/CQ masks, heads/tails, queued SQEs, CQEs, SQPOLL thread stats, registered files, registered buffers, poll list, CQ overflow list, and optional NAPI state.

## Control Flow
`io_uring_show_fdinfo()` tries to acquire `ctx->uring_lock` to avoid ABBA deadlock with seq-file locking. The internal printer snapshots ring indices, iterates pending SQEs and CQEs with bounds capped by ring size, handles SQE128/CQE32 layouts, and conditionally prints SQPOLL and NAPI fields. Overflow CQEs are printed under `completion_lock`.

## Dependencies
It depends on procfs/seq_file, io_uring op definitions, resource tables, filetable helpers, SQPOLL timing, NAPI config, cancel hash tables, and ring layout flags.

## Integration Points
Proc file code calls `io_uring_show_fdinfo()` for io_uring fds. It uses `io_slot_file()` from `filetable.h` and opcode names from opdef code.

## Risks
The output is intentionally best-effort and may be imprecise for active rings because some fields are read without `uring_lock` or from userspace-owned heads. It must avoid deadlocking with proc seq locks and avoid trusting corrupt SQ indices.

## Test/Build Signals
Compiled with `CONFIG_PROC_FS`. Runtime validation is reading `/proc/<pid>/fdinfo/<fd>` for rings with SQEs, CQEs, registered files/buffers, SQPOLL, overflow, and NAPI settings.
