# Research: sources/linux/drivers/gpu/drm/amd/amdkfd/kfd_interrupt.c

## Purpose
This file provides the generic KFD interrupt buffering and deferred workqueue layer. Hardware IH entries are accepted by generation-specific interrupt classes, copied into a KFD FIFO, and later processed outside hard-interrupt context.

## Important APIs/Data Structures
Public functions are `kfd_interrupt_init`, `kfd_interrupt_exit`, `enqueue_ih_ring_entry`, and `interrupt_is_wanted`. The internal worker is `interrupt_wq`, and the FIFO reader is `dequeue_ih_ring_entry`. The main state is stored in `struct kfd_node`: `ih_fifo`, `interrupt_lock`, `interrupt_work`, `interrupts_active`, and the device-level `ih_wq`. `KFD_IH_NUM_ENTRIES` fixes the internal queue at 16384 entries.

## Control Flow
Initialization allocates a byte FIFO sized by the device IH entry size, lazily allocates a high-priority unbound workqueue shared by nodes, initializes the spinlock and work item, marks interrupts active, and publishes state with `smp_wmb`. Exit disables interrupts under the spinlock and frees the FIFO. `enqueue_ih_ring_entry` checks for FIFO overflow, warns ratelimited, and copies one IH entry. `interrupt_wq` repeatedly obtains a linear FIFO pointer, calls the selected generation-specific `interrupt_wq` callback, skips the consumed bytes, and reschedules itself if it has run for more than one second. `interrupt_is_wanted` calls the selected `interrupt_isr` callback and returns whether the entry should be queued.

## Dependencies
The file depends on Linux `kfifo`, workqueues, spinlocks, and KFD private node/device definitions. It delegates all hardware-specific interrupt interpretation to `node->kfd->device_info.event_interrupt_class`.

## Integration Points
KGD/amdgpu interrupt delivery calls `interrupt_is_wanted` and then enqueues wanted entries. Generation files such as `kfd_int_process_v9.c`, `v10.c`, `v11.c`, and `v12_1.c` plug into the callback table. Process, debugger, queue, and SMI events are all reached indirectly through those callbacks.

## Risks
The FIFO is fixed-size and has no hardware back-pressure; overflow loses interrupts. The comments assume a single reader and writer, so re-entrancy or multiple producers would violate `kfifo` usage assumptions. `kfd_interrupt_exit` frees the FIFO after disabling active interrupts but does not flush work here, so callers must order teardown so queued work cannot use freed node state. Long batches are rescheduled to avoid soft lockups, which can delay event delivery under heavy interrupt load.

## Test/Build Signals
Build signals include `kfifo` and workqueue API compatibility. Runtime signals include no FIFO overflow warnings under normal workloads, correct deferred delivery from all generation classes, no use-after-free during device teardown, and bounded worker time with rescheduling under interrupt storms.
