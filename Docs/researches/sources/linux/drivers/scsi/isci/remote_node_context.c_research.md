# Research: sources/linux/drivers/scsi/isci/remote_node_context.c

## Purpose
`remote_node_context.c` implements the runtime state machine for an ISCI remote node context (RNC), the software object that owns a remote node index and posts the corresponding SCU remote-node context into controller SRAM. It handles construction of the hardware context buffer, posting and invalidating the RNC, suspend/resume sequencing, destruction callbacks, and the gate checks used before I/O or task-management requests can target a remote device.

## Important APIs and Data Structures
The public entry points are `rnc_state_name()`, `sci_remote_node_context_construct()`, `sci_remote_node_context_is_ready()`, `sci_remote_node_context_is_suspended()`, `sci_remote_node_context_event_handler()`, `sci_remote_node_context_destruct()`, `sci_remote_node_context_suspend()`, `sci_remote_node_context_resume()`, `sci_remote_node_context_start_io()`, `sci_remote_node_context_start_task()`, and `sci_remote_node_context_is_safe_to_abort()`.

The central object is `struct sci_remote_node_context`, defined in `remote_node_context.h`. This file also directly programs `union scu_remote_node_context` buffers from `scu_remote_node_context.h`, using `rnc->ssp` fields for both SSP-style SAS targets and SATA/STP targets. State is carried by `struct sci_base_state_machine`, with state handlers stored in `sci_remote_node_context_state_table`.

Important private helpers include `sci_rnc_by_id()` for validating a remote-node index against `isci_host` tables, `sci_remote_node_context_construct_buffer()` for filling SCU context memory, `sci_remote_node_context_validate_context_buffer()` and `sci_remote_node_context_invalidate_context_buffer()` for posting context commands, and callback helpers that preserve caller notification through asynchronous state changes.

## Control Flow
Construction zeroes the RNC, assigns `remote_node_index`, sets `RNC_DEST_UNSPECIFIED`, and initializes the state machine to `SCI_RNC_INITIAL`. Resume from `SCI_RNC_INITIAL` builds the SCU RNC buffer and transitions to `SCI_RNC_POSTING`, whose enter action marks the hardware context valid and posts either `SCU_CONTEXT_COMMAND_POST_RNC_32` or `SCU_CONTEXT_COMMAND_POST_RNC_96`. When `SCU_EVENT_POST_RNC_COMPLETE` arrives, the event handler moves to `SCI_RNC_READY`.

Destruction sets `RNC_DEST_FINAL` and usually moves active, ready, or suspended RNCs into `SCI_RNC_INVALIDATING`. The invalidating enter action terminates outstanding requests, marks the context invalid, and posts `SCU_CONTEXT_COMMAND_POST_RNC_INVALIDATE`. On `SCU_EVENT_POST_RNC_INVALIDATE_COMPLETE`, the state machine either returns to `SCI_RNC_INITIAL` for final destruction or reposts the context.

Suspend can be requested while ready, posting, resuming, invalidating, or already suspended. Ready RNCs post a software suspend command for normal or link-hang suspends and enter `SCI_RNC_AWAIT_SUSPENSION`; hardware suspend events then move to either `SCI_RNC_TX_SUSPENDED` or `SCI_RNC_TX_RX_SUSPENDED`. TX/RX suspend increments `suspend_count`, aborts requests pending abort, wakes the host event queue, and may continue a deferred resume/destroy transition. Resume from a suspended state either posts `SCU_CONTEXT_COMMAND_POST_RNC_RESUME` or invalidates/reposts for expander-attached SATA devices that need NCQ mapping state cleared.

## Dependencies
This file includes `host.h`, `isci.h`, `remote_device.h`, `remote_node_context.h`, `scu_event_codes.h`, and `scu_task_context.h`, plus `<scsi/sas_ata.h>`. It depends on `dev_is_sata()`, `rnc_to_dev()`, `idev_to_ihost()`, `sci_remote_device_node_count()`, `sci_remote_device_post_request()`, `sci_remote_device_terminate_requests()`, `sci_remote_device_abort_requests_pending_abort()`, `sci_port_setup_transports()`, `isci_dev_set_hang_detection_timeout()`, and the generic SCI state-machine helpers.

Hardware constants come from `scu_event_codes.h` and `scu_task_context.h`: RNC post, invalidate, suspend, and resume command encodings plus RNC completion/suspend event encodings. The code also depends on `isci_host` owning valid `device_table` and `remote_node_context_table` entries for a given RNI.

## Integration Points
Remote devices embed an RNC and call this module during device start, stop, task start, I/O start, abort, and error-recovery paths. Request completion handling calls `sci_remote_node_context_suspend()` when selected SCU completion codes imply that a suspend event is coming. The host event thread is signaled with `wake_up()` or `wake_up_all()` after destruction and suspension changes so higher layers can continue pending cleanup or abort work.

The RNC buffer construction integrates controller user parameters, SAS address layout, physical port index, connection rate, port width, and SATA-vs-SSP timeout choices into the hardware ABI declared by `scu_remote_node_context.h`.

## Risks
The state machine is sensitive to asynchronous hardware events arriving while another transition is pending. `destination_state` is used as a compact deferred-transition protocol; incorrect updates can lose callbacks or resume a node that should be destroyed. Expander-attached SATA takes a different resume path than direct-attached SATA, so changing that logic risks stale TCi-to-NCQ tag mappings. `sci_rnc_by_id()` can return `NULL`, but context buffer users assume the remote-node index is valid. Several paths use wakeups and memory barriers, so changes must preserve ordering for event-thread observers.

## Test and Build Signals
Compile coverage should include `drivers/scsi/isci/` with warnings enabled, because the file relies on bitfield layouts, enum names, and `fallthrough` annotations. Useful runtime signals are successful device discovery, RNC post/invalidate completions, absence of `dev_warn()` messages from unexpected event/state pairs, successful suspend/resume after link errors, and successful aborts after `SCI_RNC_TX_RX_SUSPENDED`. SATA tests should cover direct-attached and expander-attached devices because they post different RNC sizes and resume differently.
