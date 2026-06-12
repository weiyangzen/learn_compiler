# Research: sources/linux/arch/powerpc/platforms/cell/spufs/fault.c

## Purpose
- Handles deferred SPU exception processing in process context after interrupt handlers capture raw fault state.
- Converts saved class-0 and class-1 fault information into restartable page-fault handling, event returns, or Unix signals.

## Important APIs/Data Structures
- `spufs_handle_event()`: central policy function mapping SPU faults to either `event_return` bits or signals.
- `spufs_handle_class0()` and `spufs_handle_class1()`: exported handlers consumed by `run.c`.
- Uses `ctx->csa.class_0_*` and `ctx->csa.class_1_*` fields as the handoff format from interrupt context.

## Control Flow
- `spufs_handle_class0()` inspects pending class-0 bits, reports DMA alignment/invalid-command/SPU-error conditions, clears the saved pending mask, and returns `-EIO` if anything fired.
- `spufs_handle_class1()` reads saved DAR/DSISR values, ignores non-storage-fault cases, switches accounting to I/O wait, releases the context lock, tries `hash_page()` first, then falls back to `copro_handle_mm_fault()`, reacquires the state lock, clears saved fault state, and either restarts DMA or reports a data-storage event.
- `spufs_handle_event()` either records `SPE_EVENT_*` flags for event-enabled contexts or sends a process signal such as `SIGSEGV`, `SIGBUS`, or `SIGILL`.

## Dependencies
- Depends on `force_sig_fault()` exported from `spu_base.c`.
- Uses PowerPC MM fault helpers and MFC DSISR bit definitions.
- Relies on `spuctx_switch_state()` from `sched.c` for utilization accounting.

## Integration Points
- `spu_base.c` IRQ handlers stash class-0/class-1 information and wake `run.c`.
- `run.c` calls these handlers after each stop and before returning status to userspace.
- `backing_ops.c` and `hw_ops.c` both provide the `restart_dma()` backend that this file invokes after successful fault resolution.

## Risks
- Correct lock dropping/reacquisition around MM fault resolution is essential; the code explicitly sleeps outside `state_mutex`.
- Signaling semantics depend on whether `SPU_CREATE_EVENTS_ENABLED` was used, so callers must interpret `event_return` and stop reasons correctly.
- Error returns are coarse: class-0 faults collapse to `-EIO`, even though the underlying causes differ.

## Test/Build Signals
- Built into `spufs.o`.
- Page-fault recovery success is indirectly visible through resumed DMA and updated fault counters in the `stat` file exposed by `file.c`.
