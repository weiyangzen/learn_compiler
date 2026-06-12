# Research: sources/linux/drivers/firmware/arm_scmi/powercap.c

## Purpose

`powercap.c` implements the SCMI Powercap protocol. It discovers powercap domains, validates power-cap and PAI ranges, exposes cap/PAI/measurement operations, supports enable/disable semantics for protocol v2, initializes fast channels, manages measurement notification thresholds, and registers cap/measurement change notifications.

## Important APIs/Data Structures

- `struct powercap_info` stores domain count, notification command availability, per-domain runtime states, and public per-domain powercap info.
- `struct scmi_powercap_state` tracks software-visible enable state, last nonzero cap, measurement notification enabled state, and packed low/high thresholds.
- `struct scmi_powercap_info` is populated per domain with capabilities, ranges, scale flags, hierarchy parent, fast-channel info, and name.
- Wire structs represent domain attributes, cap/PAI set, async cap-set completion, measurement get, notification enable with thresholds, and event payloads.
- `powercap_proto_ops` exports domain info, cap get/set/enable, PAI get/set, measurements get, and threshold get/set.
- `powercap_events`, `powercap_event_ops`, and `powercap_protocol_events` support cap-changed and measurements-changed events.

## Control Flow

Initialization queries protocol attributes for domain count and notification command availability, allocates domain info and state arrays, then iterates every domain. Domain attribute parsing records capability flags, power units, ranges, sustainable power, accuracy, parent id, and optional extended name. It validates PAI and cap min/max/step consistency and verifies parent ids. Any domain attribute failure aborts the whole protocol init. Domains advertising fast channels get cap and PAI get/set MMIO mappings. For protocol v2 and newer, initialization reads the current cap to seed `last_pcap` and enabled state.

Cap get chooses fast-channel MMIO if available, otherwise sends `POWERCAP_CAP_GET`. Cap set validates configurability and range, uses fast channel or SCMI message, optionally waits for asynchronous delayed response, and records the last nonzero cap for v2. Public cap set rejects zero; zero is reserved for enable/disable internals. Cap enable set for v2 replays the last nonzero cap to enable or sends zero to disable, then reads back the actual platform cap to update enabled state. Cap enable get also reads current platform state.

PAI get/set mirror cap operations with PAI-specific range/capability checks. Measurements get validates monitoring support and returns average power and PAI. Threshold set stores packed thresholds and, if measurement notification is already enabled, reissues the notify command with updated thresholds.

Notification support maps event ids to either `POWERCAP_CAP_NOTIFY` or `POWERCAP_MEASUREMENTS_NOTIFY`, checks per-domain support flags, sends enable/disable commands, tracks measurement notification state, and converts raw payloads into public cap-changed or measurements-changed reports. Measurements notification enable requires previously configured nonzero thresholds.

## Dependencies

The file depends on bitfield helpers, MMIO accessors, module support, SCMI tracepoints, public SCMI protocol definitions, and local `protocols.h`/`notify.h`. It uses core transfer ops, delayed-response handling, protocol message checks, extended-name helper, fast-channel helper, and private protocol storage from `driver.c`.

## Integration Points

- Registered by `driver.c` via `scmi_powercap_register()`.
- Consumed by SCMI powercap frontend/client drivers through `struct scmi_powercap_proto_ops`.
- Uses SCMI notification core for cap and measurement change events.
- Uses common fast-channel setup and doorbell ringing for low-latency cap/PAI operations.
- Uses delayed-response support in `driver.c` for asynchronous cap set when firmware supports it and the caller does not ignore delayed responses.

## Risks

- Several public operations index `pi->states[domain_id]` before full validation or rely on `scmi_powercap_dom_info_get()`; callers must pass valid domain ids, especially for cap enable paths.
- Measurement notification enable fails if thresholds are both zero, so clients must configure thresholds before registering/enabling measurement events.
- Protocol v2 enable/disable state is inferred by reading cap value; firmware may ignore disable due to other agents, and the code intentionally reflects the read-back state.
- Fast-channel MMIO paths bypass normal message status checking after setup and depend on accurate firmware-provided mappings.
- Domain hierarchy validation aborts initialization on inconsistent parent ids, making one bad firmware domain disable the whole protocol.
- Range validation requires min/max and step consistency; firmware that reports fixed limits with configurable flags mismatched will fail protocol init.

## Test/Build Signals

- Build coverage requires SCMI Powercap protocol, tracepoints, and notification support.
- Runtime signals include inconsistent PAI/CAP config errors, inconsistent parent ID errors, invalid measurement threshold errors, fast-channel tracepoints, and notification enable debug failures.
- Useful tests include protocol v1 versus v2 behavior, configurable and fixed cap/PAI domains, async cap set with delayed response, enable/disable read-back, measurement threshold updates while notifications are enabled, fast-channel fallback, and bad firmware domain validation.
