# Research: sources/linux/io_uring/msg_ring.c

## Purpose
This file implements `IORING_OP_MSG_RING`, allowing one io_uring to post data CQEs or install fixed files into another io_uring.

## Important APIs/Data Structures
The local `io_msg` command payload stores target/source files, task-work callback, user data, length/result, command, source fd, destination fd or CQE flags, and message flags. Exported APIs are `io_msg_ring_prep()`, `io_msg_ring()`, `io_msg_ring_cleanup()`, and `io_uring_sync_msg_ring()`.

## Control Flow
Prep validates SQE fields and copies message parameters. Issue verifies the target file is an io_uring file, then dispatches `IORING_MSG_DATA` or `IORING_MSG_SEND_FD`. Data messages either post an aux CQE directly under the target context or allocate a temporary request and queue remote task_work when the target requires task-complete ordering. FD messages grab a source fixed file from the sender, install it into the target fixed-file table, and optionally post a notification CQE.

## Dependencies
It depends on `io_uring.h`, `rsrc.h`, `filetable.h`, and io_uring UAPI message flags. It uses VFS file refs, task_work, nospec fd handling, per-context locks, and request cache allocation for remote CQE posting.

## Integration Points
`opdef.c` wires this file to `IORING_OP_MSG_RING` and cleanup. `io_uring_sync_msg_ring()` provides synchronous data-message support for paths that have an SQE but not a source request. Fixed-file install integrates with the target ring resource table.

## Risks
Cross-context locking can deadlock if lock ordering is wrong; the code uses trylock and `-EAGAIN` to punt when the source lock is already held. Remote task-work delivery depends on a live submitter task and disabled-ring checks. FD message overflow can leave the file installed but the notification CQE missing, requiring sender recovery.

## Test/Build Signals
Signals include data CQEs appearing on target rings, `IORING_MSG_RING_FLAGS_PASS` CQE flags, fixed-file installation into target tables, `IORING_MSG_RING_CQE_SKIP`, `-EAGAIN` retry behavior, disabled target `-EBADFD`, and cleanup dropping grabbed source files.
