# Research: sources/linux/include/trace/events/netlink.h

## Purpose
Defines the `netlink` trace system for extended ACK messages reported through netlink.

## Important APIs/Data Structures
`TRACE_EVENT(netlink_extack)` records a message string supplied by netlink error-reporting code.

## Control Flow
When netlink code attaches an extack message, the tracepoint copies the string into trace storage and prints it as the event payload.

## Dependencies
Includes `linux/tracepoint.h`; expects callers to pass a valid C string for the extack message.

## Integration Points
The generated `trace_netlink_extack()` hook lets tracing tools observe human-readable netlink validation or policy errors without instrumenting each netlink family.

## Risks
Messages may contain user-relevant configuration details. Null or transient strings must not be passed unless handled by the call site. String-heavy events can add overhead when enabled.

## Test/Build Signals
Build validates the single string trace schema. Runtime validation is enabling `netlink:netlink_extack` and provoking a netlink request that returns an extended ACK.
