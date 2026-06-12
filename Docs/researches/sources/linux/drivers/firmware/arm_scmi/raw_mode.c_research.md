# Research: sources/linux/drivers/firmware/arm_scmi/raw_mode.c

## Purpose
`raw_mode.c` implements SCMI Raw mode, a debugfs-only development and CI facility for injecting bare SCMI messages and snooping replies, delayed responses, notifications, and unexpected/error messages through the configured SCMI transport.

## Important APIs/Data Structures
`struct scmi_raw_queue` owns a free buffer pool, queued messages, locks, and waitqueue for one reply/notification/error stream.

`struct scmi_raw_mode_info` is the raw instance state: SCMI handle, transport descriptor, TX capacity, common queues, optional per-channel queues, waiter pools, workqueue, debugfs dentry, and devres group.

`struct scmi_xfer_raw_waiter` tracks sent raw xfers that must be waited and released asynchronously from the userspace write path.

`struct scmi_raw_buffer` holds one complete little-endian SCMI message including header and optional status.

`struct scmi_dbg_raw_data` is per-open debugfs file state with TX/RX staging buffers and optional preferred channel ID.

Debugfs file operations expose `message`, `message_async`, `message_poll`, `message_poll_async`, `notification`, `errors`, and `reset`, plus per-channel message entries when multiple channels exist.

## Control Flow
Initialization allocates reply/notification/error queues, optional per-channel queues, waiters, and the worker workqueue, then creates the debugfs files under `raw`.

On write, `scmi_dbg_raw_mode_common_write()` gathers one full binary message, builds a raw xfer in `scmi_xfer_raw_get_init()`, registers it in-flight using the caller-supplied token, selects a channel, optionally enables polling or async completion, sends it through `desc->ops->send_message()`, and queues a waiter.

`scmi_xfer_raw_worker()` later waits for immediate and optional delayed responses, marks TX done through the transport, traces completion, releases the xfer, and recycles the waiter.

On RX, the SCMI core calls `scmi_raw_message_report()` for valid replies/notifications. It collects header, status where applicable, and payload into a raw buffer and wakes readers. Error paths call `scmi_raw_error_report()`, which fetches the payload into a temporary xfer and reports it to the errors queue.

On read, debugfs dequeues one raw buffer, copies it to userspace, returns EOF at message boundary, then recycles the buffer.

## Dependencies
The file depends on debugfs, waitqueues, workqueues, xarrays, lists, spinlocks, mutexes, SCMI core raw helpers declared in `common.h`, transport ops from `struct scmi_desc`, and SCMI tracepoints.

## Integration Points
SCMI core owns lifecycle through `scmi_raw_mode_init()` and `scmi_raw_mode_cleanup()`. RX and error paths integrate through `scmi_raw_message_report()` and `scmi_raw_error_report()`. Transport behavior is abstracted through `desc->ops`, including send, mark-txdone, fetch-response, and polling support.

## Risks
Raw mode intentionally lets userspace choose tokens and messages, so duplicate sequence numbers can cause temporary in-flight registration failures. Reply queues are not circular and can exhaust if userspace does not read responses. Notification and error queues overwrite oldest entries when full. Polling is only allowed when the transport advertises support. Because this feature can interfere with normal SCMI drivers, production builds should keep raw mode disabled unless explicitly needed.

## Test/Build Signals
Build coverage depends on the raw-mode Kconfig path in the SCMI core. Runtime signals include creation of `/sys/kernel/debug/scmi/<id>/raw`, successful writes to message files, readable replies with EOF boundaries, poll readiness on queued data, and logged raw initialization/reset messages. Failure signals include buffer exhaustion warnings, in-flight registration retry warnings, unsupported polling errors, and delayed-response timeout logs.
