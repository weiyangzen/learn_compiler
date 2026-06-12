# Research: sources/linux/drivers/net/dsa/mv88e6xxx/trace.h

## Purpose

This header declares trace events for mv88e6xxx ATU violations. It defines a shared event class and specific member/miss/full violation events with consistent payload and formatting.

## Important APIs and Data Structures

- `TRACE_SYSTEM mv88e6xxx` names the trace subsystem.
- `DECLARE_EVENT_CLASS(mv88e6xxx_atu_violation, ...)` captures device name, source port ID, port vector, MAC address, and FID.
- `DEFINE_EVENT(...)` instances, below the event class in the file, specialize the common ATU violation payload for specific violation types.
- Payload fields use `__string`, `__field`, and `__array` tracepoint macros, including an Ethernet address array of `ETH_ALEN`.

## Control Flow

Tracepoint fast assignment copies input arguments into trace entry storage, including `dev_name(dev)` and the MAC address. Print formatting emits device, source port, port vector, MAC, and FID when the trace event is read.

## Dependencies

The header depends on Linux tracepoint, device, and Ethernet headers. It is instantiated by `trace.c` and can be included by violation handling code to call generated trace helpers.

## Integration Points

ATU or global interrupt handling code can emit these trace events when the switch reports address table violations. The events integrate with the kernel tracing filesystem and perf tooling.

## Risks

Tracepoint argument order and types must match generated call sites. Device pointers and MAC address buffers must be valid during trace assignment. Adding fields changes trace ABI expectations for tooling.

## Test and Build Signals

Build validates trace macro expansion and generated symbols. Runtime validation is enabling the mv88e6xxx trace events and confirming violation events include expected port, MAC, and FID values.
