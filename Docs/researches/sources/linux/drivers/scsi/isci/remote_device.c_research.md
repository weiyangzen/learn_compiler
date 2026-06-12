# Research: sources/linux/drivers/scsi/isci/remote_device.c

## Purpose

`remote_device.c` implements ISCI remote device lifecycle and I/O state handling. It constructs devices discovered by libsas, allocates remote node contexts, starts and stops devices, routes unsolicited frames/events, manages STP/SMP substates, coordinates request termination, and integrates abort/reset recovery.

## Important APIs/Data Structures

- Public entry points include `sci_remote_device_suspend`, `sci_remote_device_stop`, `sci_remote_device_frame_handler`, `sci_remote_device_event_handler`, `sci_remote_device_start_io`, `sci_remote_device_start_task`, `sci_remote_device_complete_io`, `sci_remote_device_post_request`, `sci_remote_device_terminate_requests`, `isci_remote_device_found`, `isci_remote_device_gone`, `isci_remote_device_stop`, `isci_remote_device_suspend_terminate`, `isci_remote_device_resume_from_abort`, `isci_remote_device_is_safe_to_abort`, and `isci_dev_set_hang_detection_timeout`.
- `struct isci_remote_device` is defined in `remote_device.h`; this file mutates flags, krefs, port/domain pointers, state machine, RNC, request counters, working request, not-ready reason, and abort-resume callbacks.
- `sci_remote_device_state_table` maps `SCI_DEV_*`, `SCI_STP_DEV_*`, and `SCI_SMP_DEV_*` states to enter/exit handlers.
- Request accounting pairs `sci_remote_device_start_request` and `common_complete_io`, combining remote-device counters with port-level `sci_port_start_io`/`sci_port_complete_io`.
- RNC integration is through `sci_remote_node_context_*` operations for construct, start I/O, start task, suspend, resume, destruct, event handling, and abort-safety checks.

## Control Flow

- Device discovery enters through `isci_remote_device_found`: allocate an idle device slot, initialize kref/list state, attach it to the port and libsas device, set start pending, construct direct-attached or expander-attached state, start the device, publish `dev->lldd_dev` on success, and wait for ready.
- Construction initializes the state machine and RNC. Direct-attached construction derives port width from the port phy mask and connection rate from the port. Expander-attached construction limits connection rate by device link rate and uses width 1.
- Starting resumes the RNC, changes to starting, and eventually transitions to ready. Ready entry chooses STP idle for SATA/STP devices, SMP idle for expanders, or generic ready for SSP/end devices.
- I/O start paths depend on state: generic ready starts directly, STP idle moves to command or NCQ state, STP NCQ only accepts NCQ requests, SMP idle moves to SMP command, and busy/error/resetting states reject new work.
- Completion calls request completion, port completion, decrements the device request count, then returns STP/SMP substates to idle or awaits reset when hardware reports reset-required status.
- Frame handling routes SSP tagged frames to the matching request, forwards command-state frames to `working_request`, and detects SATA NCQ error FIS frames that move the device to NCQ error.
- Stop paths mark devices gone, disable new lookups, terminate or wait for outstanding requests, destruct the RNC, remove the device from the port list, and drop the kref.
- Abort paths suspend the RNC, terminate selected or all requests, optionally resume from abort with callback preservation, and wait on the host event queue.

## Dependencies

- Includes `port.h` for port request accounting, port properties, link speed, and hang-detection timeout control.
- Includes `remote_device.h` for the public structure, flags, state enum, and prototypes.
- Depends on request, task, remote-node-context, event-code, and controller helpers not implemented in this listed file set.
- Uses kernel bit operations, krefs, wait queues, spinlocks, and libsas `domain_device` / `sas_task` properties.

## Integration Points

- `port.c` supplies port lifecycle services used whenever a remote-device request starts or completes.
- `remote_device.h` exposes this file's entry points to libsas integration and request/error-handling code.
- `registers.h` is not used directly here, but `sci_remote_device_post_request` builds hardware post context commands that ultimately target controller registers.
- `port.h`'s `remote_dev_list` is maintained here when devices are found or deconstructed.

## Risks

- State-specific I/O acceptance is complex, especially STP NCQ, STP command, NCQ error, ATAPI error, and await-reset paths. A wrong transition can block recovery or allow invalid commands.
- Request counters and krefs must match exactly. Leaks block stop/destruct; premature puts can free an active device.
- Stop and abort flows wait for suspend-count changes or empty request counts with timeouts. Missed wakeups or RNC state mismatches can cause long stalls.
- `isci_remote_device_alloc` sets `IDEV_ALLOCATED` before checking `node`; the warning path returns `NULL` without clearing the bit in the shown code.
- `isci_remote_device_gone` assumes `dev->lldd_dev` is valid enough for debug printing and stop, so caller ordering matters.
- NCQ error handling intentionally terminates outstanding requests after suspending the device; incorrect FIS classification may over-terminate or miss required reset recovery.

## Test/Build Signals

- Build signals include agreement among `remote_device.h`, `port.h`, request types, RNC helpers, event-code helpers, and libsas types.
- Runtime signals include device found/gone logs, wrong-state warnings, abort/resume timeout warnings, terminate timeout warnings, and request completion errors.
- Validation should cover direct-attached SATA, SSP/SAS end devices, expander/SMP devices, NCQ and non-NCQ SATA I/O, SMP command serialization, device removal with active I/O, abort of one request, abort of all requests, NCQ error FIS, and reset-required completion.
- No standalone tests are present; confidence comes from kernel build plus libsas discovery and error-handling scenarios.
