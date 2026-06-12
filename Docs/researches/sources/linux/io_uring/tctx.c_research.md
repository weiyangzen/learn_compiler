# Research: sources/linux/io_uring/tctx.c

## Purpose
Manages per-task io_uring state: task contexts, io-wq offload creation, task-to-ring mappings, registered ring fds, cleanup on exit, and restriction cloning across fork.

## Important APIs/Data Structures
Uses `struct io_uring_task` from core types and `struct io_tctx_node` from `tctx.h`. Public APIs include `io_uring_alloc_task_context`, `__io_uring_add_tctx_node`, `__io_uring_add_tctx_node_from_submit`, `io_uring_del_tctx_node`, `io_uring_clean_tctx`, `io_uring_unreg_ringfd`, `io_ringfd_register`, `io_ringfd_unregister`, and `__io_uring_fork`.

## Control Flow
Task context allocation creates io-wq offload state, initializes inflight counters, xarray mappings, wait queues, and task_work. Adding a context node enforces single-issuer rules, allocates context if absent, applies io-wq worker limits, installs a node in the task xarray and ring tctx list, and caches the last ring. Cleanup removes mappings, starts io-wq idle/exit, unregisters ring fds, and frees restrictions. Ring-fd registration copies user updates, validates io_uring fds, installs them into per-task slots, and writes assigned offsets back.

## Dependencies
Depends on io-wq creation and worker control, xarrays, per-cpu counters, task_work, BPF restriction cloning, file refs, and core ring locks.

## Integration Points
Submission paths call `io_uring_add_tctx_node`. `register.c` uses ring-fd register/unregister. SQPOLL creates a task context for the SQ thread. Cancellation and teardown use tctx lists to find task-associated rings.

## Risks
Task/ring mapping lifetime is race-sensitive during exit, cancellation, and ring teardown. Registered ring fd slots must balance `fget`/`fput`. Single-issuer and submitter-task checks must prevent cross-task misuse.

## Test/Build Signals
Build validates io-wq and xarray integration. Runtime signals include first submission from a task, task exit cleanup, registered ring fds, forked restrictions, single-issuer rejection, and io-wq worker-limit propagation.
