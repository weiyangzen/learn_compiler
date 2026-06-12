# Research: sources/linux/drivers/media/platform/amphion/vpu_msgs.c

## Purpose

This file implements firmware interrupt and message dispatch for Amphion VPU cores and instances. It receives mailbox IRQ codes, drains firmware RPC message buffers, converts firmware events to generic message IDs, queues per-instance messages, invokes codec-specific callbacks, and unblocks pending command waits.

## Important APIs/Data Structures

- `struct vpu_msg_handler` maps generic message IDs to per-instance handler functions and marks string-bearing messages for termination.
- `handlers[]` covers start/stop, memory request, sequence header, resolution change, input done, frame request/release, encode done, decode/picture done, EOS, unsupported stream, firmware exception, skipped picture, and firmware debug text.
- Public work callbacks are `vpu_inst_run_work()`, `vpu_msg_run_work()`, `vpu_msg_delayed_work()`, and ISR entry `vpu_isr()`.
- Per-core and per-instance `kfifo` buffers decouple mailbox IRQ receipt from handler execution.

## Control Flow

- `vpu_isr()` runs from mailbox callback context. It completes boot/snapshot completions for special IRQ codes, enqueues the IRQ code into `core->msg_fifo`, and queues core message work.
- `vpu_msg_run_work()` drains core IRQ codes with `vpu_core_run_msg_work()` and requeues delayed work to catch pending messages.
- `vpu_isr_thread()` handles boot sync by sending firmware RPC offset, boot address, and init-done mailbox messages; other IRQ codes trigger `vpu_handle_msg()`.
- `vpu_handle_msg()` repeatedly reads firmware RPC events through `vpu_iface_receive_msg()`, converts message IDs, finds the target instance by firmware index, records receive-stage flow, calls `vpu_response_cmd(..., handled=0)`, and queues the full packet to the instance FIFO.
- `vpu_inst_run_work()` drains an instance FIFO and calls `vpu_session_handle_msg()` for each event.
- `vpu_session_handle_msg()` converts the event ID again, selects a handler, unpacks payloads through `vpu_iface_unpack_msg_data()` where needed, calls `vpu_inst_ops` callbacks, and then calls `vpu_response_cmd(..., handled=1)`.
- Delayed work also scans instance FIFOs and schedules their workers if headers are pending.

## Dependencies

- Uses `vpu_core_find_instance()` from `vpu_core.c`, command-response helpers from `vpu_cmds.c`, mailbox send helpers from `vpu_mbox.c`, and firmware interface wrappers from `vpu_rpc.h`.
- Uses V4L2 error handling through `vpu_v4l2_set_error()` and codec callbacks in `vpu_inst_ops`.
- Uses kfifo, workqueues, mutexes, and completion/wait queue interactions.

## Integration Points

- Mailbox receive callback in `vpu_mbox.c` enters this file through `vpu_isr()`.
- Codec front ends receive events through `vpu_inst_ops` callbacks: decoder sequence headers/frame stores/EOS and encoder memory/input/encoded/stop events.
- Command synchronization depends on the two-stage `vpu_response_cmd()` calls in this file.
- Core firmware boot and snapshot waits complete here when special IRQ codes are received.
- Debug flow history is updated for received messages under `cmd_lock`.

## Risks

- Message FIFO overflow logs an error but can drop firmware events, causing command waits or V4L2 buffers to hang.
- Instance lookup races with teardown are mitigated by `vpu_inst_get()`/`vpu_inst_put()`; callers must preserve this pattern.
- String events require explicit null termination based on firmware-provided length to avoid over-read in logs.
- Command completion semantics depend on whether a response is considered handled before or after callbacks; moving callbacks can break synchronous command waits.
- Delayed work masks missed scheduling but can also hide timing bugs in immediate message processing.

## Test/Build Signals

- Build signal: public work functions match initializers in `vpu_core.c` and instance setup code.
- Boot signal: boot completion and sync handshakes complete firmware startup.
- Runtime signal: expected firmware events produce matching V4L2 buffer completions, memory allocation callbacks, and EOS/source-change events.
- Error signal: unsupported stream or firmware exception logs should set V4L2 error state and mark the core hang mask for exceptions.
