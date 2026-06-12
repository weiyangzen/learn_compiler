# Research: sources/linux/include/linux/io_uring_types.h

## Purpose
This header defines core in-kernel data structures and flags for io_uring contexts, requests, task state, rings, resources, work items, and completion metadata. It is mostly a shared internal type contract used by io_uring implementation files and command integrations.

## Important APIs/Data Structures
Important flags include `IO_URING_F_*` issue/context flags, `IO_RING_F_*` context state flags, and `REQ_F_*` request flags encoded as `io_req_flags_t`. `struct io_ring_ctx` is the central ring context, grouping submission state, completion state, task-work lists, timeout lists, fixed resources, restrictions, NAPI state, mapped regions, and synchronization primitives. `struct io_kiocb` represents an in-flight request. Other key structures include `io_uring_task`, `io_rings`, `io_submit_state`, `io_file_table`, `io_hash_table`, `io_br_sel`, `io_cqe`, `io_cmd_data`, and `io_overflow_cqe`.

## Control Flow
The structures support the io_uring lifecycle from submission-ring consumption through request preparation, optional async work, poll/task-work completion, CQE production, overflow handling, and resource cleanup. Request-private command data is overlaid on `struct io_cmd_data` and validated through `io_kiocb_to_cmd()`. Task-work callbacks use `struct io_tw_req` and `io_req_tw_func_t`.

## Dependencies
The header includes block device types, hashtable support, task-work callbacks, bitmaps, lockless lists, and UAPI io_uring definitions. It references many kernel subsystems by pointer, including files, credentials, mm, xarrays, wait queues, futex, NAPI, BPF, block plugs, and mapped memory regions.

## Integration Points
Core io_uring code, uring command drivers, network support, block paths, resource registration, BPF filtering, and task exit/fork integration all share these definitions. The `io_rings` layout is directly shared with userspace through mmap offsets defined by the io_uring UAPI.

## Risks
Many fields have cacheline and locking assumptions documented in comments; moving or misusing them can hurt performance or race. Request flags are space-sensitive, with `__REQ_F_LAST_BIT` acting as an overflow guard. The shared userspace ring layout must remain ABI-compatible. Some fields are valid only under specific flags, locks, or config options.

## Test/Build Signals
Compilation with io_uring, futex, net busy poll, and BPF-related options exercises conditional fields. Runtime signals include io_uring setup/mmap ABI tests, request flag behavior, fixed-resource registration, cancellation, overflow CQEs, multishot requests, and task-work completion tests.
