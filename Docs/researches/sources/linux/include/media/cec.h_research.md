# Research: sources/linux/include/media/cec.h

## Purpose
This header is the kernel-facing HDMI CEC core interface. It defines CEC adapter state, filehandle queues, transmit bookkeeping, adapter callbacks, core registration APIs, message/event injection helpers, and EDID physical-address parsing helpers.

## Important APIs/Data Structures
- `struct cec_devnode` models the `/dev/cecX` character device, registration state, locks, and open filehandles.
- `struct cec_data`, `struct cec_msg_entry`, `struct cec_event_entry`, and `struct cec_fh` represent queued transfers, messages, events, and per-filehandle state.
- `struct cec_adap_ops` is the driver callback table for enable, monitor modes, logical address programming, transmit, status, error injection, and high-level receive/configured hooks.
- `struct cec_adapter` stores core adapter state: queues, threads, locks, capabilities, logical/physical addresses, counters, notifier/pin integration, debugfs, and input device data.
- Public APIs include `cec_allocate_adapter()`, `cec_register_adapter()`, `cec_unregister_adapter()`, `cec_delete_adapter()`, `cec_s_log_addrs()`, `cec_s_phys_addr()`, `cec_s_conn_info()`, `cec_transmit_msg()`, transmit-done helpers, receive helpers, pin-event queue helpers, and EDID/DRM connector helpers.

## Control Flow
Drivers allocate an adapter with callback operations, register it under a parent device, configure logical and physical addresses, and report hardware events back to the core. Userspace and kernel callers enqueue transmit requests through the core; low-level hardware completion calls `cec_transmit_done*()` or `cec_transmit_attempt_done*()`. Received messages enter the core through `cec_received_msg*()`, where they are queued to filehandles or passed to high-level callbacks. EDID parsing helpers locate or set the CEC source physical address.

## Dependencies
The header depends on kernel device, cdev, poll, fs, kthread, timer, and CEC UAPI function definitions, plus `<media/rc-core.h>`. Optional fields are gated by `CONFIG_CEC_NOTIFIER` and `CONFIG_CEC_PIN`; public functions are real only when `CONFIG_CEC_CORE` is reachable, otherwise stubs are provided.

## Integration Points
It integrates CEC-capable HDMI/display drivers, pin-based CEC drivers, remote-control input handling, debugfs status, EDID parsing, DRM connector metadata, and userspace `/dev/cecX` access. The notifier and pin headers build on top of this adapter definition.

## Risks
Lock ordering matters: `cec_devnode.lock` must be held before `lock_fhs` when manipulating filehandles. Adapter lifecycle races are mitigated by `cec_get_device()`, but callers must follow the refcount protocol. Transmit queue limits, timeout handling, aborted transmissions, and logical-address reconfiguration are concurrency-sensitive. Disabled-core stubs can make code compile but not provide real runtime behavior.

## Test/Build Signals
Build configurations should cover CEC core enabled and disabled, notifier enabled, and pin enabled. Tests should cover adapter registration/unregistration races, open/release refcounting, transmit completion statuses, blocking and nonblocking transmit paths, receive queue overflow limits, EDID source physical address parsing, physical-address invalidation, and monitor mode accounting.
