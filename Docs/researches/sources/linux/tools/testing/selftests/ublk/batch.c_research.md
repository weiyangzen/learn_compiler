# Research: sources/linux/tools/testing/selftests/ublk/batch.c

## Purpose
This file implements userspace support for `UBLK_F_BATCH_IO` in the `kublk` test server, including fetch-buffer setup, commit-buffer allocation, batched prep/fetch/commit uring commands, and queue-to-thread mapping.

## Important APIs and Data Structures
Important structures are `batch_commit_buf`, `batch_fetch_buf`, `ublk_batch_elem`, `allocator`, `ublk_thread`, and `ublk_queue`. Public functions include `ublk_batch_prepare()`, `ublk_batch_alloc_buf()`, `ublk_batch_free_buf()`, `ublk_batch_queue_prep_io_cmds()`, `ublk_batch_start_fetch()`, `ublk_batch_compl_cmd()`, `ublk_batch_prep_commit()`, `ublk_batch_commit_io_cmds()`, `ublk_batch_complete_io()`, and `ublk_batch_setup_map()`.

## Control Flow
A thread first calls `ublk_batch_prepare()` to calculate per-thread queue count, commit buffer geometry, command flags, and local buffer indexes. Allocation creates page-aligned mlocked commit buffers and io_uring provided-buffer rings for fetch buffers. Fetch completions decode tags and dispatch target `queue_io()`. Completed target I/O is appended to per-queue commit buffers and later submitted as `UBLK_U_IO_COMMIT_IO_CMDS`.

## Dependencies
It depends on liburing, ublk uring command UAPI, `allocator` helpers from `utils.h`, page allocation/locking, and structures declared in `kublk.h`.

## Integration Points
It is called from `kublk.c` thread setup and event handling when device flags include `UBLK_F_BATCH_IO`. Shell tests `test_batch_01.sh` through `test_batch_03.sh` exercise this path.

## Risks
Buffer-index accounting is subtle, especially with auto buffer registration and N:M queue/thread mappings. Several paths assert on unexpected kernel results. Memory locking can fail but only logs an error. Dynamic load balancing is explicitly unsupported.

## Test/Build Signals
Build success requires batch UAPI definitions. Runtime signals include successful batch tests, absence of duplicate/bad tag logs, and expected completion of prep/fetch/commit commands.
