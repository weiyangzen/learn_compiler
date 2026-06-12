# Research: sources/linux/drivers/media/cec/core/cec-adap.c

## Purpose
This file implements the central CEC adapter state machine: event/message fanout, transmit queueing and completion, received-message processing, physical/logical address configuration, monitor mode accounting, and debug status output.

## Important APIs/Data Structures
Externally visible helpers include `cec_get_edid_phys_addr`, `cec_fill_conn_info_from_drm`, `cec_queue_pin_cec_event`, `cec_queue_pin_hpd_event`, `cec_queue_pin_5v_event`, `cec_transmit_done_ts`, `cec_transmit_attempt_done_ts`, `cec_transmit_msg`, `cec_received_msg_ts`, `cec_s_phys_addr`, `cec_s_phys_addr_from_edid`, `cec_s_conn_info`, and `cec_s_log_addrs`. Internal structures revolve around `struct cec_adapter`, `struct cec_fh`, `struct cec_data`, `struct cec_msg`, and `struct cec_event`.

## Control Flow
Open file handles receive queued messages and events through `cec_queue_msg_fh()` and `cec_queue_event_fh()`. `cec_transmit_msg_fh()` validates and enqueues a message, then `cec_thread_func()` wakes, selects the first transmit, computes signal-free timing and retry attempts, and calls the driver `adap_transmit` op. Driver completion returns through `cec_transmit_done_ts()` or `cec_transmit_attempt_done_ts()`, which update status counters, retry if needed, queue monitor copies, wait for replies, or complete blocked callers. `cec_received_msg_ts()` validates incoming messages, matches replies, dispatches core processing through `cec_receive_notify()`, and queues follower/monitor deliveries.

## Dependencies
The file depends on DRM connector/EDID helpers, CEC framework headers, Linux workqueues, waitqueues, list handling, ktime, and the adapter operation callbacks declared by `struct cec_adap_ops`. Optional RC integration uses the RC core when enabled.

## Integration Points
Hardware drivers call transmit and receive completion helpers from interrupt or worker context. The ioctl layer in `cec-api.c` calls `cec_transmit_msg_fh()` and address setters. `cec-core.c` starts `cec_thread_func()` and exposes debugfs status. `cec-notifier.c` feeds connector information and physical address changes into `cec_s_phys_addr()` and `cec_s_conn_info()`.

## Risks
The adapter lock protects most state, so callback paths must not violate lock expectations. Timeout and retry handling must match hardware behavior, especially when hardware already performs retries. Message validation is protocol-sensitive; incorrect broadcast/directed rules or reply matching can break userspace and cause spurious feature-abort responses. Monitor counters must be balanced on mode changes and file release to avoid leaving hardware monitor modes enabled.

## Test/Build Signals
Test signals include successful CEC transmit/receive via `/dev/cec*`, correct nonblocking and blocking transmit completion, reply timeout behavior, monitor-all and monitor-pin events, logical-address claiming, EDID physical address propagation, and readable debugfs `status` output. Build signals include successful CEC core builds with and without RC, notifier, and pin options.
