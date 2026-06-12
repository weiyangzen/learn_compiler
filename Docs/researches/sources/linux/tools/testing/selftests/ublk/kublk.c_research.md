# Research: sources/linux/tools/testing/selftests/ublk/kublk.c

## Purpose
This is the main ublk userspace control and I/O server used by the ublk selftests. It creates, starts, stops, recovers, lists, resizes, and quiesces ublk devices and runs target-specific io_uring request loops.

## Important APIs and Data Structures
Core APIs include control helpers for `UBLK_U_CMD_*`, target registration via `tgt_ops_list`, queue/thread init and teardown, `ublk_queue_io_cmd()`, event handling, daemon startup, shared-memory zero-copy registration, and command handlers `cmd_dev_add()`, `cmd_dev_del()`, `cmd_dev_stop()`, `cmd_dev_list()`, `cmd_dev_get_features()`, `cmd_dev_update_size()`, and `cmd_dev_quiesce()`. `struct dev_ctx`, `struct ublk_dev`, `struct ublk_queue`, and `struct ublk_thread` are central.

## Control Flow
`main()` parses global and target options, validates data-copy and integrity mode combinations, passes target-specific options through, and dispatches a subcommand. Add/recover creates or resumes a ublk device, sets params, starts a foreground or detached daemon, initializes queues and io_uring rings, and runs handler threads. Delete/stop/list/features/update/quiesce issue control uring commands to `/dev/ublk-control`.

## Dependencies
It depends on liburing, pthreads, eventfd, SysV shared memory, Unix sockets, inotify, Linux ublk UAPI, block ioctls, and target implementations in the other ublk C files.

## Integration Points
It is built as `kublk` by the ublk Makefile and is the command used by all ublk shell tests through `test_common.sh`.

## Risks
The file coordinates many global resources: daemon processes, device nodes, queue threads, shared memory, registered buffers, and kernel control state. Option validation is critical because incompatible copy modes can hang or corrupt tests. Detached daemon startup uses fork/eventfd/shm synchronization.

## Test/Build Signals
Build requires current ublk headers and liburing. Runtime signals include `kublk features`, `list` output with state/pid, shell test pass/fail, and kernel/device node state transitions under `/dev/ublkcN` and `/dev/ublkbN`.
