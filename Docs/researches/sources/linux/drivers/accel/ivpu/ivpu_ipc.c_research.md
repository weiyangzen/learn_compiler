# Research: sources/linux/drivers/accel/ivpu/ivpu_ipc.c

## Purpose
Implements IVPU firmware IPC over shared BO-backed TX/RX buffers and interrupt-driven FIFO notifications, supporting both synchronous request/response exchanges and asynchronous callback consumers.

## Important APIs/Data Structures
- Internal TX staging struct: `struct ivpu_ipc_tx_buf`.
- Message formatting helpers: `ivpu_ipc_msg_dump`, `ivpu_jsm_msg_dump`, and `ivpu_ipc_rx_mark_free`.
- TX path: `ivpu_ipc_tx_prepare`, `ivpu_ipc_tx_release`, and `ivpu_ipc_tx`.
- RX queueing: `ivpu_ipc_rx_msg_add`, `ivpu_ipc_rx_msg_del`, `ivpu_ipc_match_consumer`, and `ivpu_ipc_rx_need_wakeup`.
- Public APIs: `ivpu_ipc_consumer_add/del`, `ivpu_ipc_send`, `ivpu_ipc_receive`, `ivpu_ipc_send_receive_internal`, `ivpu_ipc_send_receive`, `ivpu_ipc_send_and_wait`, `ivpu_ipc_irq_handler`, `ivpu_ipc_irq_work_fn`, `ivpu_ipc_init/fini/enable/disable/reset`.

## Control Flow
The IPC lifecycle is:
1. `ivpu_ipc_init` allocates shared TX/RX BOs, creates a TX gen_pool, initializes locks/lists, and zeros the memory.
2. A caller registers an `ivpu_ipc_consumer` for a channel.
3. `ivpu_ipc_send` reserves a TX slot, builds IPC and JSM headers, assigns a request ID, flushes WC writes, and pushes the TX VPU address to hardware.
4. `ivpu_ipc_irq_handler` drains the hardware RX FIFO, maps IPC/JSM payloads out of shared RX memory, matches them to consumers by channel and request ID, and queues them either to a wait queue or callback list.
5. `ivpu_ipc_receive` blocks until a queued message or abort, copies out the response, reports firmware-side errors, and frees the RX slot.
6. Timeout-aware wrappers perform heartbeat checks and trigger PM recovery on stuck firmware.
7. Disable/reset paths abort pending consumers and zero the shared rings.

## Dependencies
- Uses Linux genalloc, highmem, runtime PM, waits, IVPU GEM, hardware register access, JSM type helpers, PM recovery, and tracing hooks.

## Integration Points
- Boot uses a dedicated boot-message channel to wait for firmware readiness.
- JSM command paths across the driver use the send/receive helpers.
- IRQ work dispatch integrates with the system workqueue for async callbacks.

## Risks
- Shared-memory IPC combines firmware ABI, allocation state, interrupts, and wait-queue logic; bugs can deadlock boot or command submission.
- RX messages are matched by channel and request ID, so consumer lifetime bugs can cause dropped or misrouted responses.
- Timeout handling escalates to recovery only after a heartbeat probe, which is correct but adds complexity to failure analysis.

## Test/Build Signals
- Build signal is strong because boot and JSM traffic depend on this implementation.
- Runtime signals are successful boot notifications, working request/response exchanges, proper async callback delivery, timeout-driven recovery, and clean IPC disable/reset behavior.
