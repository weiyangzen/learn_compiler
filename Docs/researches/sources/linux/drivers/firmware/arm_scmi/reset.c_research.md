# Research: sources/linux/drivers/firmware/arm_scmi/reset.c

## Purpose
`reset.c` implements the standard SCMI Reset protocol. It discovers reset domains, exposes reset/assert/deassert/latency/name operations, and integrates reset-issued notifications into the SCMI notification framework.

## Important APIs/Data Structures
`enum scmi_reset_protocol_cmd` defines reset-domain attributes, reset command, notification command, and extended-name command IDs.

`struct reset_dom_info` stores per-domain async reset support, notification support, latency, and name.

`struct scmi_reset_info` stores the domain count, whether `RESET_NOTIFY` exists, and the per-domain array.

`reset_proto_ops` exposes `num_domains_get`, `name_get`, `latency_get`, `reset`, `assert`, and `deassert`.

`reset_protocol_events` advertises `SCMI_EVENT_RESET_ISSUED`.

## Control Flow
Initialization allocates `scmi_reset_info`, reads protocol attributes, checks whether `RESET_NOTIFY` is supported, allocates the domain array, and queries each domain's attributes. Extended names are fetched for v3+ domains that advertise them.

Reset operations validate the domain, set asynchronous flags for autonomous resets when supported, and send `RESET`. Asynchronous resets wait for delayed response via `do_xfer_with_response()`.

Notification enablement sends `RESET_NOTIFY`; received payloads are converted into `scmi_reset_issued_report` with agent, domain, and reset state.

## Dependencies
The file depends on `protocols.h`, `notify.h`, `linux/scmi_protocol.h`, module support, SCMI core xfer ops, protocol helpers, and SCMI public reset/event structures.

## Integration Points
The protocol registers as `SCMI_PROTOCOL_RESET` with exported reset ops and notification events. Kernel reset-controller or platform consumers acquire these ops through the public SCMI API.

## Risks
Domain attribute fetch failures during initialization are ignored in the loop, so individual domain data can remain defaulted. Async behavior relies on firmware correctly issuing delayed responses. Notification support requires both command-level support and per-domain attribute support.

## Test/Build Signals
Build is through the SCMI reset protocol object and `DEFINE_SCMI_PROTOCOL_REGISTER_UNREGISTER(reset, scmi_reset)`. Runtime signals include debug version logging, successful domain discovery, reset operation return codes, and reset notification delivery.
