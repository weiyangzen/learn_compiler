# Research: sources/linux/drivers/firmware/arm_scmi/driver.c

## Purpose

`driver.c` is the central ARM SCMI core driver. It binds the platform `arm-scmi` device to a selected transport, builds SCMI channels from device tree, owns transfer allocation and response matching, registers built-in SCMI protocol implementations, exposes protocol handles to SCMI bus clients, initializes notifications/debugfs/raw mode, and tears the stack down on remove or module exit.

## Important APIs/Data Structures

- `struct scmi_info` is the per-SCMI-instance root: device, transport descriptor, revision data, public `scmi_handle`, TX/RX transfer pools, protocol/channel IDRs, implemented-protocol list, active DT protocols, notification private data, bus notifiers, debugfs, and raw-mode handle.
- `struct scmi_xfers_info` owns transfer slot allocation via `xfer_alloc_table`, a free xfer hlist, a pending-xfer hash table keyed by SCMI sequence token, and `xfer_lock`.
- `struct scmi_protocol_instance` wraps one initialized protocol for one SCMI instance, including refcount, protocol descriptor, private data, negotiated/effective version, and embedded `scmi_protocol_handle`.
- Exported/externally consumed helpers include `scmi_protocol_register()`, `scmi_protocol_unregister()`, `scmi_protocol_acquire()`, `scmi_protocol_release()`, raw-mode helpers, notification instance data setters/getters, `scmi_revision_area_get()`, `scmi_setup_protocol_implemented()`, and `scmi_inflight_count()`.
- The protocol handle exposes `xfer_ops` (`xfer_get_init`, `do_xfer`, `do_xfer_with_response`, `xfer_put`) and `helpers_ops` (`extended_name_get`, iterator helpers, protocol-message checks, fast-channel setup, doorbell ring).
- The public SCMI handle gives device-managed protocol acquire/get/put methods and transport atomic-mode query to SCMI client drivers.

## Control Flow

Module initialization prepares quirks, transport message/shmem operation tables, debugfs, registers all built-in protocols, then registers the `arm-scmi` platform driver. Probe validates the transport descriptor, allocates `scmi_info`, initializes IDRs/mutexes/notifiers, sets public handle callbacks, creates TX/RX channels, initializes transfer pools, enables debugfs/raw mode if configured, initializes notification core, acquires the mandatory Base protocol, records the instance globally, enables matching quirks, and creates SCMI protocol devices for DT children implemented by firmware.

Transfers start in protocol code via `xfer_get_init()`, which allocates a preallocated `scmi_xfer`, assigns a monotonically biased sequence token, registers it in the pending hash, and sizes TX/RX buffers. `do_xfer()` selects the protocol TX channel, sets polling state, stamps the protocol id, sends through `desc->ops->send_message()`, waits by completion or transport polling, converts SCMI status to Linux errno, marks TX done, and traces. `do_xfer_with_response()` adds delayed-response waiting for asynchronous commands.

RX callbacks demultiplex by message type. Notifications allocate from the RX pool, fetch payload, trace, call `scmi_notify()`, optionally report raw messages, return the xfer, and clear P2A channels. Responses acquire the matching pending xfer by token, validate state transitions including out-of-order delayed responses, fetch payload, complete synchronous or delayed completion, optionally report raw messages, and release the busy/refcounted xfer.

Protocol instances are lazily initialized on first use. The core loads/registers protocol descriptors, negotiates versions when platform firmware advertises a newer version than the agent supports, calls `instance_init`, stores the instance in `info->protocols`, and registers protocol events. Last release deregisters events, calls optional `instance_deinit`, removes the IDR entry, drops the module reference, and releases the protocol devres group.

Remove shuts down raw mode and notifications, removes the instance from the global list, destroys protocol/channel IDRs and active-node references, unregisters notifiers, frees channels, and releases the instance ID. Module exit unregisters protocols and the platform driver, then removes debugfs.

## Dependencies

This file depends on Linux core APIs for platform drivers, device tree, IDR/IDA, xarray, hashtable, refcounting, completions, spinlocks, mutexes, devres, debugfs, module loading, device links, tracepoints, and I/O mapping. It uses local SCMI interfaces from `common.h`, `notify.h`, `quirks.h`, and `raw_mode.h`, and relies on transport descriptors implementing `scmi_desc` operations such as channel setup/free, send, fetch, polling, clear, and optional max-message queries.

## Integration Points

- SCMI transport drivers pass platform data containing the transport descriptor and a writable `core_ops` pointer; this file fills RX callback and bad-message trace operations.
- SCMI bus client drivers receive handles and device links when binding to `scmi_device` instances.
- Built-in and vendor protocols register descriptors in the global `scmi_protocols` xarray; vendor protocols can be auto-loaded by module alias.
- Protocol implementations use common helpers for extended names, iterated responses, message attributes, and fast channels.
- Notification support is initialized per handle and protocol events are registered from each protocol instance.
- Raw mode and debugfs integrate through optional Kconfig paths and per-instance debug directories.

## Risks

- Transfer token reuse and late firmware responses are correctness-sensitive; the monotonic token selection and pending hash must stay synchronized under `xfer_lock`.
- RX path runs in interrupt context, so allocation pressure, slow transport callbacks, and excessive logging can affect latency.
- Out-of-order delayed responses are tolerated by state promotion, but malformed firmware can still trigger invalid-state errors or lost completions.
- Channel setup reuses Base channels when child nodes have no dedicated channel; incorrect DT or transport `chan_available()` behavior can route protocol traffic unexpectedly.
- Protocol version negotiation falls back to best-effort supported versions after failures, explicitly without guaranteed backward compatibility.
- Fast-channel mapping trusts firmware-reported sizes and addresses after validation; wrong firmware data can disable fast channels or cause unsafe MMIO access if transport/firmware is faulty.
- Device/request notifiers and protocol devres release ordering are coupled to SCMI bus lifetime; changing lock order can introduce deadlocks around protocol release and registered handlers.

## Test/Build Signals

- Build coverage comes from `CONFIG_ARM_SCMI_PROTOCOL`, transport Kconfig selections (`CONFIG_ARM_SCMI_HAVE_TRANSPORT`, `CONFIG_ARM_SCMI_HAVE_SHMEM`, `CONFIG_ARM_SCMI_HAVE_MSG`), optional debug counters, debugfs, and raw-mode configs.
- Runtime signals include probe logs for transport selection and max message settings, Base protocol acquire failures, protocol-not-implemented errors for DT children, debugfs counters under `scmi/<id>/transport/counters`, and tracepoints from `trace/events/scmi.h`.
- Useful validation scenarios are synchronous commands, polling-only transports, delayed-response commands, notification traffic, protocol lazy loading/release, DT child protocols with and without dedicated channels, and forced transport timeout paths.
