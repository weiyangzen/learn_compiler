# Research: sources/linux/arch/powerpc/platforms/cell/spufs/run.c

## Purpose
- Implements the actual `spu_run` execution loop for one `spufs` context.
- Coordinates scheduler activation, isolate-mode setup, stop handling, SPU-originated syscall callbacks, and final status return to userspace.

## Important APIs/Data Structures
- `spufs_stop_callback()`: IRQ-level callback that copies stop/class fault data from `struct spu` into `ctx->csa` and wakes waiters.
- `spu_stopped()`: determines whether the SPU has reached a stop condition meaningful to the run loop.
- `spufs_run_spu()`: exported top-level run syscall implementation.
- Helpers `spu_setup_isolated()`, `spu_run_init()`, `spu_run_fini()`, `spu_handle_restartsys()`, and `spu_process_callback()`.

## Control Flow
- `spufs_run_spu()` serializes callers with `run_mutex`, acquires the context, updates scheduling info, enables the SPU, and runs `spu_run_init()`.
- The main loop sleeps on `ctx->stop_wq` until `spu_stopped()` or a scheduler notification fires, then processes SPU syscall stops (`0x2104`), class-1 faults, class-0 faults, and pending host signals.
- `spu_process_callback()` fetches a `struct spu_syscall_block` from SPU local store, temporarily releases the context mutex, calls `spu_sys_callback()`, handles restartable return codes, writes the result back into local store, advances NPC, and resumes execution.
- `spu_run_fini()` removes the context from the runqueue, snapshots final status/NPC, updates utilization state, logs a switch event, releases the state lock, and translates pending host signals to `-ERESTARTSYS`.

## Dependencies
- Depends on `spu_sys_callback()` from `spu_callbacks.c`.
- Uses scheduler services from `sched.c` (`spu_activate`, `spu_yield`, accounting transitions).
- Uses fault handlers from `fault.c` and backend operations from `hw_ops.c` / `backing_ops.c`.
- Isolated mode depends on `isolated_loader` populated by `inode.c`.

## Integration Points
- Entered from the `spu_run` syscall path exposed through `spu_syscalls.c` and registered by `inode.c`.
- `spu_base.c` class-0/1/2 interrupts eventually wake this run loop through installed callbacks.
- `file.c` exposes many of the same state elements that this loop manipulates, such as NPC, stop status, and mailbox state.

## Risks
- The loop depends on disciplined lock dropping and reacquisition around waits and syscall callbacks; errors can deadlock or corrupt state transitions.
- Isolated-mode setup directly manipulates MFC control and temporarily elevates privilege state on the SPU, so failures can leave hardware in a sensitive mode.
- Restarting POSIX-like syscalls from an SPU context is intentionally approximate and documented as semantically imperfect.

## Test/Build Signals
- Built into `spufs.o`.
- Successful `spu_run` behavior should produce stop statuses/NPC updates visible through syscall results and through `stat` / `.ctx` debug files.
