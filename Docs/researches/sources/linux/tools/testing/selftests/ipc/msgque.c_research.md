# Research: sources/linux/tools/testing/selftests/ipc/msgque.c

## Purpose

`msgque.c` validates SysV message queue checkpoint/restore primitives by creating a queue, copying its messages with `MSG_COPY`, removing it, recreating it with the original queue ID through `/proc/sys/kernel/msg_next_id`, restoring messages, and verifying content/order before destruction.

## Important APIs and Data Structures

- `struct msg1` stores a message size, type, and fixed text buffer.
- `struct msgque_data` stores the queue key, queue ID, mode, byte/count metadata, and copied messages.
- `fill_msgque()` sends two known messages.
- `dump_queue()` discovers queue stats using `MSG_STAT` and copies messages with `msgrcv(..., MSG_COPY)`.
- `restore_queue()` writes `msg_next_id`, creates the queue with `IPC_CREAT | IPC_EXCL`, and replays messages.
- `check_and_destroy_queue()` drains and validates the restored queue, then removes it with `IPC_RMID`.

## Control Flow

`main()` skips unless running as root, derives a key with `ftok()`, creates a queue, fills it, dumps queue metadata and messages, destroys it, restores it with the same ID, validates the restored content, and exits via kselftest pass/fail helpers.

## Dependencies

The test depends on SysV IPC message queue support, root access to `/proc/sys/kernel/msg_next_id`, `MSG_COPY` support in the kernel, libc SysV IPC calls, and `kselftest.h`.

## Integration Points

It is built as `TEST_GEN_PROGS := msgque` by the IPC selftest Makefile and reports results through the kselftest C helper API. It exercises kernel IPC restore behavior used by checkpoint/restore tooling.

## Risks

The fixed scan over kernel IDs 0-255 in `dump_queue()` may miss unusual ID allocation patterns. The test assumes queue contents fit the fixed `MAX_MSG_SIZE`. It requires root and mutable proc sysctl state, so unprivileged or restricted environments skip/fail. Missing `MSG_COPY` is treated as skip.

## Test and Build Signals

Build success is a clean `msgque` compile. Runtime success is one kselftest pass after queue recreate/restore/verify, with skip for non-root or unsupported `MSG_COPY`, and no leaked SysV queue after failures.
