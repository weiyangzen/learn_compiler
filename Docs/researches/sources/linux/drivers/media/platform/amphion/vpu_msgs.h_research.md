# Research: sources/linux/drivers/media/platform/amphion/vpu_msgs.h

## Purpose

This header declares the firmware interrupt and workqueue entry points for Amphion VPU message handling. It allows mailbox, core, and instance setup code to route firmware notifications into the shared message dispatcher.

## Important APIs/Data Structures

- `vpu_isr()` is the mailbox-facing IRQ-code entry point for a `struct vpu_core`.
- `vpu_inst_run_work()` is the per-instance workqueue callback that handles queued firmware events.
- `vpu_msg_run_work()` is the per-core workqueue callback that drains core IRQ/message work.
- `vpu_msg_delayed_work()` is the delayed per-core scanner for remaining core/instance FIFO data.

## Control Flow

- Mailbox RX callbacks call `vpu_isr()` with the firmware-provided IRQ code.
- Core registration initializes work items with `vpu_msg_run_work()` and `vpu_msg_delayed_work()`.
- Instance setup initializes per-instance message work with `vpu_inst_run_work()`.
- The implementation in `vpu_msgs.c` drains FIFOs, dispatches events, and wakes command waiters.

## Dependencies

- Requires `struct vpu_core` and `struct work_struct` declarations from surrounding kernel/VPU headers.
- Implemented by `vpu_msgs.c`; consumed by `vpu_mbox.c` and `vpu_core.c`.
- Depends conceptually on command response helpers and firmware RPC receive operations.

## Integration Points

- `vpu_mbox.c` uses `vpu_isr()` as the bridge from mailbox framework to VPU message logic.
- `vpu_core.c` installs the work callbacks during core registration and cancels/resumes them during PM transitions.
- Codec instances indirectly receive all firmware callbacks through the work function declared here.

## Risks

- Work callback signatures must remain compatible with Linux workqueue APIs.
- Missing scheduling or cancellation around PM can leave messages unprocessed or workers running during teardown.
- `vpu_isr()` may be called in mailbox callback context, so the implementation must stay lightweight and defer heavy work.

## Test/Build Signals

- Build signal: core work initializers and mailbox callback compile with these prototypes.
- Runtime signal: firmware IRQ codes enqueue work and eventually dispatch per-instance callbacks.
- PM signal: suspend/resume cancellation and requeueing should not lose pending messages.
