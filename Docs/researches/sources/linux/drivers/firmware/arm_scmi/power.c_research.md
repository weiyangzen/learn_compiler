# Research: sources/linux/drivers/firmware/arm_scmi/power.c

## Purpose

`power.c` implements the SCMI Power Domain protocol. It discovers power domains, exposes domain count/name/state get/set operations, and registers notification support for power state changes.

## Important APIs/Data Structures

- `struct scmi_power_info` stores notification command availability, number of domains, stats address/size, and per-domain metadata.
- `struct power_dom_info` stores per-domain capabilities for synchronous/asynchronous state set and state-change notification plus the domain name.
- Wire structs model protocol attributes, domain attributes, state set/get, state notification enable, and notification payload.
- `power_proto_ops` exports `num_domains_get`, `name_get`, `state_set`, and `state_get`.
- `power_events`, `power_event_ops`, and `power_protocol_events` register `SCMI_EVENT_POWER_STATE_CHANGED` with the notification core.

## Control Flow

Protocol initialization allocates `scmi_power_info`, queries protocol attributes for domain count and stats area, checks whether `POWER_STATE_NOTIFY` exists, allocates per-domain metadata, then loops over each domain querying domain attributes. Domain attribute parsing records supported state-set modes, notification support, short name, and optional extended name for protocol version 3 or newer.

State set creates a `POWER_STATE_SET` xfer with zero flags, domain id, and requested state, then sends it synchronously. State get sends `POWER_STATE_GET` and reads the returned state word. Notification enable/disable sends `POWER_STATE_NOTIFY` with bit 0 set or cleared. Raw notification payloads are converted into `scmi_power_state_changed_report` with timestamp, agent id, domain id, and power state.

## Dependencies

The file depends on module support, public SCMI protocol definitions from `linux/scmi_protocol.h`, and local `protocols.h`/`notify.h`. It relies on core transfer ops, protocol message checks, extended-name helper, and protocol-private storage from `driver.c`.

## Integration Points

- Registered by `driver.c` via `scmi_power_register()`.
- Consumed by SCMI power-domain frontend drivers through `struct scmi_power_proto_ops`.
- Registers power-state notifications with `notify.c`; clients register callbacks through the SCMI handle notification ops.
- Uses the common extended-name helper for `POWER_DOMAIN_NAME_GET` when supported.

## Risks

- `scmi_power_name_get()` indexes `dom_info + domain` without local bounds checks; callers must use valid domain ids from `num_domains_get`.
- Domain attribute fetch errors inside the init loop are not propagated in this file; a domain with failed attributes can leave default capability/name fields while protocol init still succeeds.
- `state_set_sync` and `state_set_async` are discovered but not enforced by `scmi_power_state_set()`, which always sends a synchronous-style request with zero flags.
- Notification report conversion does not validate that the reported domain id is within `num_domains`; source matching uses the payload-provided id.
- Stats address/size are stored but not otherwise validated or used in this implementation.

## Test/Build Signals

- Build coverage requires the SCMI Power protocol and notification header.
- Runtime signals include protocol version debug logs, notification enable failures, extended-name warnings from the common helper, and SCMI command errors from state set/get.
- Useful tests include domain discovery with v2/v3 firmware, valid and invalid domain state get/set, platforms with and without `POWER_STATE_NOTIFY`, notification payload conversion, and client behavior when a domain attribute query fails.
