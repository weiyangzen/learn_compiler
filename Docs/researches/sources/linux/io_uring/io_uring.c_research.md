# Research: sources/linux/io_uring/io_uring.c

## Purpose
This is the core io_uring implementation. It owns ring creation and teardown, syscall entry points, SQE submission, request allocation/caching, dispatch through the opcode table, CQE posting, overflow handling, task-work handoff, io-wq fallback, iopoll integration, and security/sysctl gating.

## Important APIs/Data Structures
Key exported entry points include `io_prepare_config()`, `io_submit_sqes()`, `io_poll_issue()`, `io_wq_submit_work()`, `io_file_get_normal()`, `io_file_get_fixed()`, `io_uring_ctx_get_file()`, `io_req_task_queue*()`, `io_req_post_cqe*()`, `io_post_aux_cqe()`, `io_add_aux_cqe()`, and both `io_uring_setup`/`io_uring_enter` syscalls. Central structures are `io_ring_ctx`, `io_kiocb`, `io_submit_state`, `io_defer_entry`, `io_wait_queue`, `io_rings_layout`, and `io_ctx_config`.

## Control Flow
Setup copies and validates user parameters, computes ring layout, allocates an `io_ring_ctx`, creates mapped SQ/CQ regions, creates the anonymous file, links the current task context, and returns either an installed fd or registered ring slot. `io_uring_enter()` resolves the ring file, handles loop-mode rings, SQPOLL wake/wait, direct submission, iopoll completion, or normal CQ wait. Submission consumes SQEs with `io_get_sqe()`, initializes requests with `io_init_req()`, applies restrictions/BPF filters, handles links/drains, then calls `io_queue_sqe()`. Issue dispatch resolves files and calls `io_issue_defs[opcode].issue`; completions are batched through `ctx->submit_state.compl_reqs` and flushed into the CQ with overflow fallback.

## Dependencies
The file depends on most io_uring subsystem modules: opcode definitions, task context, registration, SQPOLL, fdinfo, provided buffers, resource tables, cancellation, networking, notifications, waitid/futex, NAPI, uring_cmd, msg_ring, memmap, zero-copy receive, BPF ops/filters, timeout, poll, rw, alloc cache, eventfd, wait, and loop support. It also uses kernel facilities for anon inodes, sysctls, LSM/security, audit, task_work, percpu refs, wait queues, mm accounting, and slab caches.

## Integration Points
`io_issue_defs` from `opdef.c` is the core operation dispatch contract. `memmap.c` backs ring memory and mmap callbacks. `kbuf.c`, `rsrc`, and filetable hooks provide fixed files and provided buffers. `poll`, `timeout`, `eventfd`, `wait`, and `napi` are invoked from CQ flush/wait paths. The file operations table exposes release, mmap, get_unmapped_area, poll, and fdinfo callbacks to VFS.

## Risks
Concurrency risk is high around `uring_lock`, `completion_lock`, lockless CQ mode, task_work, iopoll lists, and exit cancellation. CQ overflow ordering is delicate because posting new CQEs while overflow entries exist can reorder multishot/link semantics. Userspace SQE reads must use stable `READ_ONCE()` patterns. Setup flag combinations are security and ABI sensitive. Request cache reuse is dangerous unless guarded by `uring_lock` and refcount rules.

## Test/Build Signals
Compile-time signals include SQE layout `BUILD_BUG_ON()` checks, opcode table initialization, config-dependent mmap callbacks, and static branch use for SQ array support. Runtime test signals include syscall validation errors, tracepoints for create/submit/complete/fail/overflow, poll readiness, sysctl/LSM denial paths, iopoll wait behavior, CQ overflow/dropped CQE reporting, and teardown warnings for leaked requests or timeout lists.
