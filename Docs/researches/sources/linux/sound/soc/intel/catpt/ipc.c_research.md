# Research: sources/linux/sound/soc/intel/catpt/ipc.c

## Purpose
`ipc.c` implements CATPT host-DSP mailbox communication and IRQ response handling. It serializes outgoing messages, copies payloads through firmware mailbox regions, waits for immediate or delayed replies, processes firmware-ready notifications, stream notifications, firmware core-dump requests, and low-level IPC interrupts.

## Important APIs/Data Structures
Important functions are `catpt_ipc_init()`, `catpt_dsp_send_msg_timeout()`, `catpt_dsp_send_msg()`, `catpt_dsp_irq_handler()`, and `catpt_dsp_irq_thread()`. `struct catpt_ipc` stores RX buffer, firmware mailbox config, default timeout, readiness, a spinlock for message state, a mutex for one-at-a-time send, and two completions for immediate and delayed replies.

## Control Flow
Firmware first sends an `fw_ready` notification that contains the mailbox address; `catpt_dsp_process_response()` reads `struct catpt_fw_ready`, arms the IPC RX buffer, and completes `cdev->fw_ready`. Sending an IPC message locks the IPC mutex, resets completions under spinlock, copies payload to outbox, writes `IPCC_BUSY`, then waits for `done_completion`. If the firmware reports `CATPT_REPLY_PENDING`, it also waits for `busy_completion`. IRQ top half handles immediate `IPCCD` replies and wakes the threaded handler for `IPCDB` delayed replies or notifications.

## Dependencies
The file uses Linux completions, spinlocks, mutexes, IRQ return types, `linux/cleanup.h` guard helpers, and CATPT mailbox/register definitions from `messages.h` and `registers.h`. Tracepoints from `trace.h` capture headers and payloads.

## Integration Points
`messages.c` builds typed IPC requests and routes them through `catpt_dsp_send_msg()`. `loader.c` waits on firmware-ready completion after releasing DSP stall. `pcm.c` receives position notifications through `catpt_stream_update_position()`. `dsp.c` provides coredump support when firmware asks for one.

## Risks
IPC readiness is disabled on communication timeout and firmware core dump, with recovery left as a TODO. Reply payload copying assumes the caller-provided size matches firmware output. Notifications for missing streams are logged and ignored. Top-half and threaded IRQ paths share mailbox state, so interrupt masking/unmasking order is critical.

## Test/Build Signals
Build signals include successful tracepoint and cleanup-guard compilation. Runtime signals include firmware-ready completion within boot timeout, no `communication severed` critical log, correct delayed-reply completion for pending messages, and valid position/glitch notification handling.
