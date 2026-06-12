# Research: sources/linux/tools/testing/selftests/ublk/file_backed.c

## Purpose
This file implements the file-backed `loop` ublk target, mapping ublk read/write/flush requests to io_uring operations on a backing file, with support for zero-copy, auto buffer registration, shared-memory zero-copy, and integrity sidecar data.

## Important APIs and Data Structures
Important helpers include `ublk_to_uring_op()`, `loop_queue_flush_io()`, `loop_queue_shmem_zc_io()`, `loop_queue_tgt_rw_io()`, `loop_queue_tgt_io()`, `ublk_loop_queue_io()`, `ublk_loop_io_done()`, `ublk_loop_memset_file()`, and `ublk_loop_tgt_init()`. It uses `struct ublk_io`, `struct ublksrv_io_desc`, `shmem_table`, and integrity helpers from `kublk.h`.

## Control Flow
Queueing dispatches by ublk op. Flush becomes fsync on the backing FD. Reads/writes compute byte offsets from sectors, optionally issue integrity I/O to the second backing file, and choose normal, fixed-buffer, auto-zc, explicit register/unregister, or shared-memory buffer paths. Completions update `io->result`, account register/unregister CQEs, and complete the ublk request when all target CQEs finish.

## Dependencies
It depends on liburing read/write/fsync operations, ublk descriptors/flags, shared-memory helpers from `kublk.c`, backing-file helpers from `common.c`, and Linux block parameter UAPI.

## Integration Points
The target is exposed as `loop` through `loop_tgt_ops` and is exercised by many generic and batch shell tests with backfiles.

## Risks
Multiple data paths make result accounting fragile, especially integrity I/O and zero-copy registration chains. Shared-memory indices and offsets must be validated. Write-zeroes and discard return `-ENOTSUP`.

## Test/Build Signals
Successful init creates device parameters based on backing file size and max buffer size. Runtime signals are successful fio, mkfs/mount, and feature tests over `/dev/ublkbN`; target errors log failed io_uring operations.
