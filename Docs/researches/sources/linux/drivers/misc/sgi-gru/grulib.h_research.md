# Research: sources/linux/drivers/misc/sgi-gru/grulib.h

## Purpose

This header defines the userspace ABI-facing constants, ioctl numbers, and request structures for the SGI GRU misc device. It bridges `/dev/gru` userspace operations to driver internals for context creation, context options, exception detail, TLB flushing, chiplet dumps, configuration queries, and kernel tests.

## Important APIs/Data Structures

- `GRU_BASENAME`, `GRU_FULLNAME`, and `GRU_IOCTL_NUM` identify the misc device and ioctl namespace.
- Ioctls include `GRU_CREATE_CONTEXT`, `GRU_SET_CONTEXT_OPTION`, `GRU_USER_GET_EXCEPTION_DETAIL`, `GRU_USER_CALL_OS`, `GRU_USER_UNLOAD_CONTEXT`, `GRU_DUMP_CHIPLET_STATE`, `GRU_GET_GSEG_STATISTICS`, `GRU_USER_FLUSH_TLB`, `GRU_GET_CONFIG_INFO`, and `GRU_KTEST`.
- `struct gru_create_context_req` carries requested data segment bytes, control blocks, thread count, options, and TLB preload count.
- `struct gru_set_context_option_req`, `struct gru_flush_tlb_req`, `struct gru_dump_chiplet_state_req`, and `struct gru_get_gseg_statistics_req` define ioctl payloads.
- `CONTEXT_WINDOW_BYTES()`, `THREAD_POINTER()`, and `GSEG_START()` help compute GSEG window addresses.

## Control Flow

Userspace opens `/dev/gru`, issues ioctls with these request structures, and maps GRU GSEG windows. The implementation uses `gru_create_context_req` to size VMA/private GTS resources, option requests to modify placement or CCH behavior, flush requests to invalidate GRU TLB entries, and dump/stat requests to copy kernel-visible state back to userspace.

## Dependencies

The file depends on GRU hardware constants and `struct gru_gseg_statistics` from `gru.h`. It uses Linux ioctl encoding macros, so structure layout is part of the kernel/userspace ABI and must remain stable for existing tools.

## Integration Points

`grumain.c`, proc/debug paths, fault handling, and user-call-os handling use these constants to interpret ioctl commands. `grukservices.c` exposes `GRU_KTEST` behavior through `gru_ktest()`. External test utilities and runtime libraries include the same ABI to configure GRU contexts.

## Risks

Changing structure fields, ioctl numbers, or alignment would break userspace ABI. Several ioctls are marked as primarily for tests or emulator/config inspection, so production code may rely on behavior that was originally diagnostic. `GRU_MAX_OPEN_CONTEXTS` is explicitly described as a temporary high testing value, suggesting resource sizing assumptions may be stale.

## Test/Build Signals

Build signal is compatibility between ioctl dispatch code and these request layouts. Runtime signals include successful context creation/mmap, option changes through `GRU_SET_CONTEXT_OPTION`, exception reads after GRU faults, user TLB flushes, and `GRU_KTEST` selecting the quicktest cases implemented in kernel services.
