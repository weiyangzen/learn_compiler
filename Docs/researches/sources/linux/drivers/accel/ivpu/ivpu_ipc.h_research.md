# Research: sources/linux/drivers/accel/ivpu/ivpu_ipc.h

## Purpose
Defines the IVPU driver's firmware IPC data structures and public APIs for synchronous and asynchronous message exchange over shared memory and interrupt-driven FIFOs.

## Important APIs/Data Structures
- Boot-channel constants: `IVPU_IPC_CHAN_BOOT_MSG` and `IVPU_IPC_BOOT_MSG_DATA_ADDR`.
- Alignment and state constants: `IVPU_IPC_ALIGNMENT`, `IVPU_IPC_HDR_FREE`, `IVPU_IPC_HDR_ALLOCATED`.
- `struct ivpu_ipc_hdr` is the packed firmware-visible IPC header carrying payload address, size, channel, node IDs, and buffer status.
- `ivpu_ipc_rx_callback_t` defines the async callback signature.
- `struct ivpu_ipc_rx_msg` stores queued receive messages and optional callbacks.
- `struct ivpu_ipc_consumer` tracks one channel consumer, request matching state, async/sync mode, queued RX messages, and wakeup primitives.
- `struct ivpu_ipc_info` owns TX/RX memory BOs, TX allocation pool, consumer lists, callback lists, request ID allocator, and enable state.
- Public APIs cover init/fini, enable/disable/reset, IRQ handling, consumer registration, send/receive, and helper request/response variants.

## Control Flow
The declared API supports the full firmware messaging loop:
1. Initialize shared TX/RX memory and consumer state.
2. Register a consumer for a channel.
3. Send a JSM request through a prepared IPC buffer.
4. Receive responses either synchronously via wait queues or asynchronously via callbacks.
5. Tear down consumers or reset IPC state during shutdown/recovery.

## Dependencies
- Includes interrupt and spinlock headers plus `vpu_jsm_api.h`.
- Forward-declares `struct ivpu_bo`.
- Implemented by `ivpu_ipc.c`.

## Integration Points
- Used by firmware boot handshakes, JSM command flows, job completion paths, and recovery logic.
- Depends on GEM BOs for shared memory and host-IP helpers for FIFO register access.

## Risks
- The structs encode both firmware ABI and driver-side queueing semantics, so layout or state changes are sensitive.
- Mixing async callback consumers and synchronous wait-based consumers requires careful matching and teardown.

## Test/Build Signals
- Build signal is strong because many firmware-facing modules depend on these declarations.
- Runtime signals are successful boot notifications, request/response matching by request ID, callback dispatch, and clean consumer abort behavior during reset.
