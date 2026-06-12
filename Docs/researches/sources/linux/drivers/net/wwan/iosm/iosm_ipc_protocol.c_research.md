# Research: sources/linux/drivers/net/wwan/iosm/iosm_ipc_protocol.c

## Purpose
This file implements the high-level IPC protocol object: coherent AP shared memory allocation, message-ring send/wait handling, doorbell triggering through PM, suspend/resume host sleep messages, and protocol init/deinit.

## Important APIs/Data Structures
Exports include `ipc_protocol_tq_msg_send`, `ipc_protocol_msg_send`, `ipc_protocol_doorbell_trigger`, `ipc_protocol_pm_dev_sleep_handle`, `ipc_protocol_s2idle_sleep`, `ipc_protocol_suspend`, `ipc_protocol_resume`, `ipc_protocol_init`, and `ipc_protocol_deinit`. It uses `struct iosm_protocol`, `struct ipc_protocol_ap_shm`, `struct ipc_protocol_context_info`, `struct ipc_rsp`, and `struct ipc_call_msg_send_args`.

## Control Flow
Init allocates a coherent AP shared-memory block, fills physical addresses for device info, head/tail arrays, and message ring, publishes the context address to MMIO, and initializes PM. Synchronous message send posts a task-queue callback that prepares a message ring entry, stores a response pointer by index, triggers head-pointer update, and waits for completion. Timeouts remove the response reference and send modem timeout uevent. Suspend/resume prepare PM state and send host sleep enter/exit messages.

## Dependencies
It depends on IMEM, protocol ops, PM, task queue, MMIO context publication, PCIe DMA coherent allocation, and uevent reporting.

## Integration Points
IMEM uses protocol for pipe open/close, feature/sleep messages, message processing, TD preparation, and doorbells. PM state is embedded in protocol and used by PCIe suspend/resume.

## Risks
Response pointers are stored in a ring indexed by prepared messages; timeout cleanup must run before late completions reuse stack response objects. Coherent memory layout must match CP firmware expectations.

## Test/Build Signals
Signals include successful DMA coherent allocation, valid context info address in MMIO, pipe/message completions before 500 ms timeouts, PM suspend/resume message success, and no stale response completions after timeout.
