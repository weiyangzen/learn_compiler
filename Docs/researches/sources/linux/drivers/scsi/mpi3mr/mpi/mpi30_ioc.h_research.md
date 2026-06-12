# Research: sources/linux/drivers/scsi/mpi3mr/mpi/mpi30_ioc.h

## Purpose
Defines the MPI 3.0 controller-management wire contract used by the mpi3mr driver for IOC initialization, facts discovery, queue creation/deletion, port enable, asynchronous events, persistent event log access, component image transfer, and IO Unit control. The file is protocol-facing rather than executable: it gives packed request/reply and event payload layouts plus status, capability, flag, action, and reason-code constants that other mpi3mr code fills, posts, and decodes.

## Important APIs/Data Structures
Important request/reply structures include `struct mpi3_ioc_init_request`, `struct mpi3_ioc_facts_request`, `struct mpi3_ioc_facts_data`, `struct mpi3_mgmt_passthrough_request`, `struct mpi3_create_request_queue_request`, `struct mpi3_delete_request_queue_request`, `struct mpi3_create_reply_queue_request`, `struct mpi3_delete_reply_queue_request`, `struct mpi3_port_enable_request`, `struct mpi3_event_notification_request`, `struct mpi3_event_notification_reply`, `struct mpi3_event_ack_request`, `struct mpi3_pel_request`, `struct mpi3_pel_reply`, `struct mpi3_ci_download_request`, `struct mpi3_ci_download_reply`, `struct mpi3_ci_upload_request`, `struct mpi3_iounit_control_request`, and `struct mpi3_iounit_control_reply`.

Event payload structures cover controller and topology changes, including GPIO/cable management, reset preparation, component image activation, device status changes, SAS discovery/broadcast/notify/topology/PHY counter/discovery-error events, PCIe enumeration/topology/error threshold events, SAS initiator status, hard reset, and diagnostic buffer status changes. Persistent Event Log structures include sequence numbers, entries, print string maps, request action payloads, and acknowledgement payloads.

Constants define IOC init message flags and driver capabilities, IOC facts capabilities/exceptions/protocol flags/personality, create queue flags, event IDs and event reason codes, PEL locales/classes/actions/statuses, component image download/upload options, IO Unit control operations and parameter indexes, primitive flags, and link/PHY control actions.

## Control Flow
There is no local function control flow. The intended protocol flow is that the driver posts IOC facts and init requests, caches `mpi3_ioc_facts_data`, creates admin/operational queues with the queue request structures, enables ports, subscribes to events with `mpi3_event_notification_request`, decodes `mpi3_event_notification_reply` and event-specific payloads, optionally acknowledges events with `mpi3_event_ack_request`, and performs management operations through PEL, CI download/upload, management passthrough, and IO Unit control requests.

Diagnostic-buffer flow is represented indirectly: `MPI3_EVENT_DIAGNOSTIC_BUFFER_STATUS_CHANGE` and `struct mpi3_event_data_diag_buffer_status_change` report released/paused/resumed/cleared state for buffers posted through the tool header. PEL flow uses an action-specific union-like tail in `struct mpi3_pel_request`, where the action constants select sequence-number, clear-marker, get-log, get-count, wait, abort, print-string, or acknowledge payloads.

## Dependencies
Depends on kernel fixed-width and endian types such as `u8`, `__le16`, `__le32`, and `__le64`, and on MPI common definitions from the included transport/header context, especially shared request header conventions, SGE layout, function codes, and status values. Higher-level mpi3mr files depend on these definitions through `mpi3mr.h`, which includes this header after common MPI headers.

## Integration Points
`mpi3mr.h` caches selected facts from `struct mpi3_ioc_facts_data` in `struct mpi3mr_ioc_facts`, exposes reset/event/PEL/diagnostic fields in `struct mpi3mr_ioc`, and declares helpers that post config, event ack, PEL, and IO Unit control operations. `mpi3mr_app.c` uses the PEL action definitions, diagnostic buffer status-change event payload, event constants, and IOC status constants while servicing BSG management commands and HDB state changes.

Other mpi3mr implementation files are expected to use the queue request structures when creating and deleting operational queues, event structures when processing firmware events, CI structures for firmware/component image operations, and IO Unit control request/reply fields for topology and device management actions.

## Risks
The layouts are firmware ABI. Field order, endian annotations, action-specific payload sizes, and constants must match controller firmware exactly; changing names is low risk, but changing values or structure layout is high risk. Several request structures use arrays of generic parameter slots with constants naming indexes, so callers can silently program the wrong field if action/index constants are mismatched.

Variable-length event and PEL payloads require careful size validation before copying from reply buffers. Event reason codes are dense and protocol-specific; missing a reason code can produce stale topology, missed reset handling, or unreleased diagnostic buffers. PEL wait/abort interactions also need balanced host tags and state tracking to avoid leaving firmware waits active.

## Test/Build Signals
Build coverage comes from compiling the mpi3mr driver with this header included by `mpi3mr.h`; ABI breakage usually appears as compile failures in request construction or reply decoding. Runtime signals should include successful IOC facts/init, queue creation/deletion, event notification and acknowledgement, port enable, PEL enable/wait/abort/get-log paths, diagnostic buffer status events, and component image command handling. Sparse/endian checking is useful because nearly every externally visible field is little-endian.
