# Research: sources/linux/drivers/firmware/arm_scmi/notify.h

## Purpose

`notify.h` defines the internal contract between SCMI protocol implementations, the SCMI core driver, and the notification core. It describes event metadata, protocol-specific notification callbacks, per-protocol event tables, and the functions used to initialize, register, dispatch, and exit notification support.

## Important APIs/Data Structures

- `SCMI_PROTO_QUEUE_SZ` sets the default per-protocol notification kfifo size to 4096 bytes.
- `struct scmi_event` describes one protocol event by event id, maximum raw payload size, and maximum converted report size.
- `struct scmi_event_ops` is the protocol callback interface:
  - `is_notify_supported()` tests whether a given event/source is supported by firmware.
  - `get_num_sources()` returns the runtime source count when not statically supplied.
  - `set_notify_enabled()` enables or disables firmware generation for one event/source.
  - `fill_custom_report()` converts a raw notification payload into the protocol-specific public report and returns its source id.
- `struct scmi_protocol_events` groups one protocol's notification descriptors: queue size, ops, event array, event count, and source count.
- Declared functions are `scmi_notification_init()`, `scmi_notification_exit()`, `scmi_register_protocol_events()`, `scmi_deregister_protocol_events()`, and `scmi_notify()`.

## Control Flow

Protocol files declare static `scmi_event` arrays and `scmi_event_ops`, wrap them in `scmi_protocol_events`, and attach the result to `struct scmi_protocol.events`. During protocol instance initialization, `driver.c` registers those events with `notify.c`. Incoming SCMI notifications are forwarded by the core RX path to `scmi_notify()`, which uses the registered metadata and protocol callbacks to queue and dispatch typed reports. On protocol release or SCMI instance exit, the deregistration/exit functions cancel notification work and release resources.

## Dependencies

The header includes Linux device, ktime, and type definitions. It forward-declares `struct scmi_protocol_handle` and relies on public SCMI protocol report types from `linux/scmi_protocol.h` being known to each protocol implementation that fills reports.

## Integration Points

- Consumed by `notify.c` as the implementation contract.
- Included by notification-capable protocols such as performance, power, and powercap.
- Included by `driver.c` for notification instance storage and lifecycle calls.
- The callback signatures mirror data already available from protocol private state and from the RX notification path.

## Risks

- `max_payld_sz` and `max_report_sz` must match the protocol payload/report structs exactly; undersizing causes dropped notifications or report buffer overflows if implementation assumptions diverge.
- `num_sources` must be correct or `get_num_sources()` must be provided; otherwise source refcount arrays in `notify.c` will be invalid.
- `fill_custom_report()` must set `src_id` consistently with the protocol source namespace because handler lookup depends on it.
- Callbacks are documented as process-context only, so protocol implementations must not assume they are safe in IRQ context even though the raw notification arrives from an IRQ path.

## Test/Build Signals

- Build failures surface when protocol event arrays or ops do not match this header's signatures.
- Runtime validation depends on protocols successfully registering events and on client notifier registration returning 0 for supported event/source tuples.
- Payload-size mismatches are reported by `scmi_notify()` as badly sized messages or by protocol `fill_custom_report()` returning NULL.
