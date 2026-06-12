# Research: sources/linux/drivers/firmware/arm_scmi/system.c

## Purpose
`system.c` implements the standard SCMI System Power protocol notification side. It discovers notification capabilities and converts System Power notification payloads into public SCMI reports.

## Important APIs/Data Structures
`SYSTEM_POWER_STATE_NOTIFY` is the only protocol-specific command in this file.

`struct scmi_system_info` stores whether graceful timeout fields are supported and whether the notify command exists.

`struct scmi_system_power_state_notifier_payld` mirrors firmware notification payload fields: agent, flags, system state, and optional timeout.

`system_protocol_events` advertises `SCMI_EVENT_SYSTEM_POWER_STATE_NOTIFIER` with one source.

## Control Flow
Initialization allocates private state, marks graceful timeout support for protocol v2+, checks command support for `SYSTEM_POWER_STATE_NOTIFY`, and stores private data.

Notification enablement sends `SYSTEM_POWER_STATE_NOTIFY` with bit 0 set or cleared. Incoming payloads are size-checked according to protocol version, converted to CPU-endian report fields, and timeout is populated only for graceful shutdown notifications when supported.

## Dependencies
The file depends on `protocols.h`, `notify.h`, public SCMI protocol definitions, module infrastructure, and SCMI core xfer/helper ops.

## Integration Points
The protocol registers as `SCMI_PROTOCOL_SYSTEM` with events but no direct ops. `scmi_power_control.c` is a primary consumer through SCMI notification registration.

## Risks
Payload size differs by version, so incorrect `graceful_timeout_supported` negotiation can reject valid payloads or accept malformed ones. Notification support is command-level only; consumers still need to handle unsupported event registration.

## Test/Build Signals
Build comes from the SCMI system protocol registration macro. Runtime validation includes version debug logs, successful protocol message check, notification enable/disable transactions, and reports delivered to System Power clients.
