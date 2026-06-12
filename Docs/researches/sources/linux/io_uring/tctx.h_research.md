# Research: sources/linux/io_uring/tctx.h

## Purpose
Declares per-task io_uring context mapping APIs and registered ring-fd helpers.

## Important APIs/Data Structures
`struct io_tctx_node` links a task, ring context, and ring-side list node. Declares task context allocation, add/remove/clean functions, registered ring fd register/unregister, and `io_uring_unreg_ringfd`. Inline `io_uring_add_tctx_node` fast-paths when the current task's last ring matches.

## Control Flow
Submission calls the inline helper; if the current task already has the same last context, it returns immediately, otherwise it falls back to the slower submit-time add path.

## Dependencies
Relies on task, list, ring context, and `io_uring_task` definitions from core io_uring/kernel headers.

## Integration Points
Used by submission, SQPOLL setup, register dispatch, and task cleanup paths.

## Risks
The `last` fast path must remain coherent with node deletion; stale `last` values could bypass required task-ring registration.

## Test/Build Signals
Build confirms prototypes across tctx users. Runtime signals are correct tctx creation on first submit and cleanup on task/ring exit.
