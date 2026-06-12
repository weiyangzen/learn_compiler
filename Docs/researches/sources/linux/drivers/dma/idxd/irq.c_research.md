# Research: sources/linux/drivers/dma/idxd/irq.c

## Purpose
This file is the interrupt-side control path for Intel IDXD work queues and device-level events. It handles the miscellaneous interrupt vector for device faults, command completions, performance monitor overflows, halt transitions, event-log processing, and interrupt-handle revocation, and it handles per-workqueue threaded interrupts that retire submitted descriptors.

## Important APIs/Data Structures
- `idxd_misc_thread()` is the top-level threaded handler for device-wide causes read from `IDXD_INTCAUSE_OFFSET`.
- `idxd_wq_thread()` is the per-workqueue threaded handler that drains submitted descriptor lists and completes finished work.
- `struct idxd_irq_entry` is the anchor for interrupt state, especially `pending_llist`, `work_list`, `list_lock`, `int_handle`, and PASID association.
- `struct idxd_desc` is the in-flight descriptor object whose completion record is examined and whose lifecycle is driven to `idxd_desc_complete()`.
- `struct idxd_evl_fault` and `struct __evl_entry` carry event-log fault information from hardware into deferred work.
- `idxd_device_reinit()`, `idxd_device_flr()`, and `idxd_halt()` encode post-halt recovery policies.
- `perfmon_counter_overflow()` from `perfmon.c` is invoked when `IDXD_INTC_PERFMON_OVFL` is asserted.

## Control Flow
- `idxd_misc_thread()` reads and acknowledges the interrupt cause register, then dispatches by bit:
- `IDXD_INTC_HALT_STATE` routes to `idxd_halt()`, which reads `GENSTATS` and either queues software reinit work, queues FLR work after masking interrupts and flushing descriptors, or quiesces the device permanently for unsupported reset types.
- `IDXD_INTC_ERR` snapshots `SWERR`, acknowledges it, wakes affected user workqueues, and logs the software error payload.
- `IDXD_INTC_INT_HANDLE_REVOKED` allocates work and runs `idxd_int_handle_revoke()`, which requests replacement interrupt handles, pauses kernel WQ submission via `percpu_ref_kill()`, swaps the handle, revives submissions, and emits a drain descriptor so stale descriptors with the old handle are eventually surfaced and cleaned up.
- `IDXD_INTC_CMD` completes the command wait object for the synchronous device-command path.
- `IDXD_INTC_PERFMON_OVFL` forwards to the PMU overflow handler.
- `IDXD_INTC_EVL` calls `process_evl_entries()`, which walks the hardware event log ring between head and tail, clearing the pending bit and scheduling per-fault work for recoverable cases.
- Fault work is deferred through `idxd_evl_fault_work()`, which copies completion-record content back to user memory for page-fault and batch-fault cases and updates per-PASID fault counters.
- `idxd_wq_thread()` is the steady-state completion path for kernel descriptors. It first scans the protected `work_list` for completed descriptors, then atomically detaches `pending_llist`, moving unfinished items to `work_list` and finishing those whose completion status is visible.

## Dependencies
- Uses register and bitfield definitions from `registers.h`, especially interrupt cause, software error, event-log, and `GENSTATS` layouts.
- Calls into broader IDXD core helpers declared in `idxd.h`, such as device reset/configure/enable, WQ enable, queue quiesce/flush, PASID counter accounting, completion copying, and descriptor completion.
- Depends on Linux workqueues, threaded IRQs, `llist`, `list_head`, `percpu_ref`, completions, and MMIO accessors.
- Depends on hardware completion-record formats defined by the DSA/IAA interfaces included through `idxd.h` and `uapi/linux/idxd.h`.

## Integration Points
- Tightly coupled with `submit.c`: submitted descriptors with `IDXD_OP_FLAG_RCI` are first published to `pending_llist` there and later consumed here.
- Tightly coupled with `perfmon.c`: overflow interrupts are only useful if PMU counters were configured and enabled there.
- Event-log handling feeds user-visible fault behavior by copying completion records back to fault addresses associated with PASIDs and workqueues.
- Halt and FLR recovery interact with device configuration and enable flows implemented elsewhere in the IDXD driver stack.

## Risks
- Interrupt-handle replacement is concurrency-sensitive. The code relies on `percpu_ref_kill()`, `wq_dead`, and a dedicated delay before drain submission to avoid reordered descriptors slipping past the drain and becoming uncollectable.
- Event-log fault servicing may fail to copy completions to user space; the code logs and increments failure counters, but the user process only observes timeouts.
- `process_evl_entries()` and completion-list handling assume hardware and software ring/list state remain coherent under concurrent IRQ activity; corruption here would strand descriptors or duplicate completion.
- The halt path has a hard failure branch that leaves the device requiring system reset, so callers above this file must tolerate permanent device loss.

## Test/Build Signals
- Build signals come from successful inclusion of `registers.h`, `idxd.h`, and Linux IRQ/workqueue primitives; this file exports `idxd_misc_thread` and `idxd_wq_thread` for the rest of the driver.
- Runtime signals include `dev_warn_ratelimited()` software error logs, halt debug/error messages, event-log warnings, and one-time warnings for unexpected interrupt-cause bits.
- PMU overflow handling, interrupt-handle revoke handling, and user-fault completion-copy paths are all runtime-only behaviors with no self-test hooks in this file.
