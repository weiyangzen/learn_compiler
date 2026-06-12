# Research: sources/linux/drivers/gpu/drm/amd/ras/rascore/ras_process.c

## Purpose
`ras_process.c` implements asynchronous RAS event processing. It maintains a FIFO of non-UMC interrupt/reset requests, tracks UMC interrupt counts atomically, runs a kernel thread, polls ECC data, logs pending bad banks, and notifies reset/poison consumers.

## Important APIs/Data Structures
Public APIs are `ras_process_init()`, `ras_process_fini()`, `ras_process_handle_ras_event()`, and `ras_process_add_interrupt_req()`. Internal state is `struct ras_process`: event FIFO, spinlock, waitqueue, interrupt request atomics, UMC interrupt count, and thread pointer. `struct ras_event_req` is the queued event payload.

## Control Flow
Init allocates the FIFO, initializes locks/waitqueue, and starts `ras_process_thread`. The thread waits for interrupts or a polling timeout, skips reset/uninitialized states, and either calls platform `async_handle_ras_event` or local processing. Local processing sends begin/end notifications, logs pending UMC banks, polls UMC ECC until expected DE count or timeout, queues RMA reset when needed, then drains non-UMC FIFO and sends poison/reset notifications.

## Dependencies
It depends on `ras.h`, `ras_process.h`, core ECC query/update APIs, UMC bad-bank logging, reset status helpers, notifier events, kernel FIFO, atomics, waitqueues, and kthreads.

## Integration Points
`ras_core_hw_init()` starts processing after storage checks. Interrupt producers call `ras_process_add_interrupt_req()`. Fatal/RMA flows can cause GPU reset notifications and FIFO clearing.

## Risks
`kfifo_len()` returns bytes, but `ras_process_non_umc_event()` uses it as an event count, which can over-iterate unless the FIFO API usage is intentionally byte-count based elsewhere. UMC polling waits up to 200 ms for data readiness. Reset handling clears pending work when mode1 reset is detected.

## Test/Build Signals
Tests should cover FIFO full, UMC interrupt aggregation, non-UMC poison requests, RMA reset flow, async callback override, kthread stop, and GPU-in-reset skip behavior. Build should verify `ras_wait_event_interruptible_timeout` and reset cause constants are available.
