# Research: sources/linux/io_uring/register.c

## Purpose
Implements the `io_uring_register()` syscall dispatcher and ring registration operations: probes, personalities, restrictions, BPF filters, files/buffers, eventfd, io-wq controls, registered ring fds, provided buffers, NAPI, clocks, cloned buffers, ZCRX, ring resize, memory regions, and query routing.

## Important APIs/Data Structures
Public symbols include `io_unregister_personality` and the syscall body `io_uring_register`. Internal helpers include `io_probe`, restriction parsing/registration, io-wq affinity/worker-limit registration, `io_register_clock`, `io_register_resize_rings`, `io_register_mem_region`, `__io_uring_register`, and blind registration helpers. `struct io_ring_ctx_rings` holds old/new ring mappings during resize.

## Control Flow
The syscall strips `IORING_REGISTER_USE_REGISTERED_RING`, validates opcode bounds, handles blind fd-less opcodes, obtains the ring file, locks `ctx->uring_lock`, and dispatches through `__io_uring_register`. The dispatcher enforces single submitter and registration restrictions, then validates per-op arguments before calling subsystem helpers. Ring resize allocates new ring/SQE regions, copies live SQ/CQ entries, swaps pointers under mmap/completion locks, RCU-publishes the new rings, and frees old mappings after synchronization.

## Dependencies
Depends on nearly every io_uring subsystem in this file set plus eventfd, msg_ring, kbuf, napi, memmap, zcrx, query, and BPF filter helpers.

## Integration Points
Acts as the main registration hub for `rsrc.c`, `tctx.c`, `sqpoll.c`, query support, and provided-buffer/NAPI subsystems. It also exposes blind register paths for operations not tied to a ring fd.

## Risks
Registration touches shared ABI and ring state. Risks include incorrect argument validation, locking inversions during SQPOLL/io-wq updates, ring resize data loss or stale mmap exposure, and restricted-ring bypasses. Copy-to-user failures after partial state changes need careful rollback.

## Test/Build Signals
Build should validate all register opcode helpers and syscall wiring. Runtime signals include liburing register tests for every opcode class, restricted rings, registered ring fds, resize with pending SQ/CQ entries, io-wq affinity/limits, blind query/restrictions/BPF, and bad-pointer validation.
