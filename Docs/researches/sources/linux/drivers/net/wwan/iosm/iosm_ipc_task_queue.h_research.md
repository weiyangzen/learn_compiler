# Research: sources/linux/drivers/net/wwan/iosm/iosm_ipc_task_queue.h

## Purpose
Declares the IOSM tasklet queue data model and APIs used to move work into serialized tasklet context. It defines the queue capacity, per-task callback payload, queue state, and lifecycle functions.

## Important APIs/Data Structures
`IPC_THREAD_QUEUE_SIZE` fixes the circular queue at 256 entries. `struct ipc_task_queue_args` stores `iosm_imem`, message pointer, completion pointer, callback function, integer argument, size, response, and copy flag. `struct ipc_task_queue` contains the spinlock, fixed argument array, and read/write positions. `struct ipc_task` groups the device pointer, allocated tasklet, and queue. APIs are `ipc_task_init`, `ipc_task_deinit`, and `ipc_task_queue_send_task`.

## Control Flow
The header describes a producer/consumer ring: producers enqueue through `ipc_task_queue_send_task`, while the tasklet consumes entries in FIFO order. Synchronous mode is represented by a non-null completion pointer; asynchronous copied messages are indicated by `is_copy` so the consumer can free them.

## Dependencies
Depends on Linux tasklets, spinlocks, completions, device structures, and IOSM `struct iosm_imem`. It must be included from contexts that already provide kernel type declarations.

## Integration Points
IOSM subsystems use this interface to serialize work originating from interrupts, OS callbacks, or other concurrent sources. The callback signature is the stable integration point for IMEM event handlers.

## Risks
The fixed queue size creates backpressure only through failure returns; no dynamic growth or blocking producer behavior is defined. Since callbacks run in tasklet context, users must avoid sleeping operations. Queue consumers and producers share raw pointers, so copied payload ownership must match the `size`/`is_copy` convention enforced by the implementation.

## Test/Build Signals
Compilation validates callback signatures and queue field usage in `iosm_ipc_task_queue.c`. Runtime validation should check that synchronous calls return callback status, asynchronous copied payloads are freed, and deinit wakes any waiters left in the queue.
