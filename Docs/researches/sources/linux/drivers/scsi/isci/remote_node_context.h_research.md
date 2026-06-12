# Research: sources/linux/drivers/scsi/isci/remote_node_context.h

## Purpose
`remote_node_context.h` declares the software model for a remote node context and the public API used to drive its lifecycle. It is the contract between remote-device management, request start/abort paths, and the lower-level SCU context commands that post, invalidate, suspend, and resume remote-node state.

## Important APIs and Data Structures
The key data structure is `struct sci_remote_node_context`. It stores the assigned `remote_node_index`, suspend metadata (`suspend_type`, `suspend_reason`, `suspend_count`), a deferred `destination_state`, an optional user callback and cookie, and a generic SCI state machine.

`enum scis_sds_remote_node_context_states` is generated from `RNC_STATES` and includes initial, posting, invalidating, resuming, ready, TX suspended, TX/RX suspended, and await-suspension states. `enum sci_remote_node_context_destination_state` records whether the current asynchronous path should end ready, final/destroyed, suspended, or suspended-then-resumed. `enum sci_remote_node_suspension_reasons` distinguishes hardware suspends, normal software suspends, and link-hang detection suspends.

Public functions include construct, readiness/suspension queries, event handling, destruct, suspend, resume, start task, start I/O, and abort-safety checks. The inline `sci_remote_node_context_is_being_destroyed()` gives callers a cheap way to identify final teardown or an unstarted RNC.

## Control Flow
This header does not implement flow, but it defines the state and API shape used by `remote_node_context.c`. Typical flow is construct in `SCI_RNC_INITIAL`, resume into posting/resuming, handle hardware events until `SCI_RNC_READY`, gate I/O through `sci_remote_node_context_start_io()`, suspend when hardware or software requires it, and destruct by invalidating and returning to initial state.

The destination-state enum is important to control flow because suspend, resume, and destruct requests can arrive while another hardware command is still outstanding. Callers pass callbacks to resume/destruct APIs and expect notification once the requested transition is complete.

## Dependencies
The header includes `isci.h` for common SCI types and state-machine declarations. It forward-declares `struct isci_request`, `struct isci_remote_device`, and `struct sci_remote_node_context` to avoid pulling in request and device definitions. It depends on SCU command and event constants such as `SCU_CONTEXT_COMMAND_POST_RNC_SUSPEND_TX_RX` and `SCU_EVENT_TL_RNC_SUSPEND_TX_RX`, which are expected to be visible through included driver headers.

## Integration Points
Remote-device code embeds or owns this structure and calls its lifecycle functions. Request code uses it to check whether a remote device is ready, suspended, safe to abort, or needs hardware-driven suspension after a completion. The host event loop observes destruction and suspension progress through wakeups emitted by the implementation.

The invalid index constant `SCIC_SDS_REMOTE_NODE_CONTEXT_INVALID_INDEX` is shared with the remote-node table allocator and with code that programs invalid STP direct-attached RNI state.

## Risks
State enum ordering is ABI-like within the driver because `rnc_state_name()` indexes the generated string table by enum value. Adding states requires keeping the state table and string table synchronized. `destination_state` has overlapping meanings across resume, suspend, and destroy; callers must not assume it is only a final target. The inline destruction check treats an initial, unspecified RNC as being destroyed, which is intentional but easy to misread as an active teardown signal.

## Test and Build Signals
Build signals are primarily compile-time: all users must agree on enum names, callback type, and function prototypes. Runtime signals come from the implementation: successful remote-device start/stop, no invalid-state warnings, and correct behavior when a task or I/O starts while the RNC is ready versus suspended. Header changes should be validated by rebuilding the ISCI driver and exercising request start, abort, reset, and device-removal paths.
