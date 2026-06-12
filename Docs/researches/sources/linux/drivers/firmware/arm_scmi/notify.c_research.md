# Research: sources/linux/drivers/firmware/arm_scmi/notify.c

## Purpose

`notify.c` implements the SCMI notification core. It lets protocol implementations describe supported events, lets SCMI client drivers register notifier blocks for `(protocol, event, source)` tuples, enables/disables event generation in firmware based on user refcounts, queues interrupt-time notification payloads, and dispatches converted event reports from workqueue context.

## Important APIs/Data Structures

- `struct scmi_notify_instance` is the per-SCMI-handle notification root. It stores the handle, pending-handler table, registered protocol table, late-init work, and shared workqueue.
- `struct scmi_registered_events_desc` represents one protocol's notification support: event ops, per-protocol queue/work item, scratch event buffer, registered events array, protocol handle, and registered-handler hash table.
- `struct scmi_registered_event` represents one event id: event descriptor, per-source refcounts, unsupported-platform flag, report buffer, and source mutex.
- `struct scmi_event_handler` represents one user-visible notification chain keyed by `(proto_id, evt_id, src_id-or-all)`, with users refcount, optional registered event pointer, notifier chain, hash node, and enabled flag.
- `struct events_queue` and `struct scmi_event_header` implement the per-protocol kfifo format: timestamp, payload size, event id, and payload bytes.
- Public core functions are `scmi_notification_init()`, `scmi_notification_exit()`, `scmi_register_protocol_events()`, `scmi_deregister_protocol_events()`, and `scmi_notify()`.
- The `notify_ops` table is attached to `scmi_handle` and exposes normal and devres-managed notifier registration/unregistration to SCMI client drivers.

## Control Flow

Initialization opens a devres group, allocates the notification instance, creates the protocol pointer array, allocates an unbound/freezable workqueue, initializes the pending hashtable, stores the instance in the SCMI handle, and publishes notifier ops.

Protocol initialization calls `scmi_register_protocol_events()`. The core validates descriptors, determines the number of sources, allocates a protocol descriptor and kfifo, preallocates one registered-event object per event, allocates per-source refcounts and report buffers, probes source support through protocol `is_notify_supported`, publishes event pointers, then publishes the protocol pointer. It schedules `scmi_protocols_late_init()` to bind previously pending handlers.

Client registration builds a key from protocol/event/source, looks for an existing registered or pending handler, or creates a new pending handler. If the related event is already registered, the handler is moved to the protocol's registered-handler table, the protocol is acquired, and firmware event generation is enabled through protocol `set_notify_enabled()` for the requested source or all sources. Unregistration removes the notifier block and drops two references: one for the lookup and one for the original registration. Last release disables event generation, frees the handler, and releases the protocol.

RX interrupt handling calls `scmi_notify()`. It retrieves the notification instance, validates event and payload size, checks kfifo capacity, enqueues a small header and payload, then queues the protocol work item. The worker drains one protocol queue sequentially, preserving order within that protocol. It handles split header/payload processing through `in_flight`, calls the protocol `fill_custom_report()` helper, then dispatches first to an all-sources chain and then to the specific source chain.

Exit clears the handle pointer, destroys the workqueue while allowing pending work to complete, and releases the notification devres group.

## Dependencies

This file uses kernel kfifo, workqueues, blocking notifier chains, hashtables, mutexes, refcounts, devres, ktime, and SCMI protocol public types from `linux/scmi_protocol.h`. It depends on `common.h` for SCMI handle/protocol acquire/release hooks and on `notify.h` for event descriptor contracts.

## Integration Points

- `driver.c` initializes/exits the notification core per SCMI instance and stores private notification data in `struct scmi_info`.
- Protocol files such as `perf.c`, `power.c`, and `powercap.c` register their event descriptors and implement the event ops consumed here.
- SCMI client drivers call `handle->notify_ops` to register `notifier_block` callbacks.
- The SCMI RX response path calls `scmi_notify()` for incoming notification messages.
- Protocol acquisition/release is integrated so active registered handlers keep the related protocol instance alive.

## Risks

- Handler lifetime is split across pending and registered hashtables; the lock order `pending_mtx` then `registered_mtx` is critical.
- `kfifo_in()` enqueues header and payload separately. The worker's `in_flight` logic is required to tolerate a split read; changes can corrupt event framing.
- Per-source refcounts use `NOTIF_UNSUPP` as a sentinel negative value in a `refcount_t`; callers must avoid normal refcount operations on unsupported sources except through the guarded paths.
- All-sources registration loops over every source, so invalid source counts from protocol init can cause broad enable/disable failures.
- The per-protocol queue can drop events under flood; the code warns and returns `-ENOMEM` but does not backpressure firmware.
- `fill_custom_report()` writes into a shared per-event report buffer during a protocol worker. This is safe for one worker per protocol queue but would be unsafe if concurrent same-protocol dispatch were introduced.
- `scmi_deregister_protocol_events()` nulls the protocol entry and cancels work, but protocol descriptors are devres-managed with the SCMI instance/protocol lifetime assumptions made by the core.

## Test/Build Signals

- Build coverage depends on protocols including `notify.h` and notification support being compiled with the SCMI core.
- Runtime signals include `SCMI Notifications - Core Enabled.`, event registration debug logs, queue-full warnings, unknown event skips, and failed enable/disable debug messages.
- Important validation scenarios are registration before protocol init, all-sources and specific-source callbacks, unsupported-source filtering, queue overflow, unregister while events are queued, and protocol removal while handlers exist.
