# Research: sources/linux/include/trace/events/mctp.h

## Purpose
`mctp.h` defines MCTP key lifecycle tracepoints for acquire and release reasons.

## Important APIs/data structures
- `TRACE_SYSTEM` is `mctp`.
- Trace events: `mctp_key_acquire`, `mctp_key_release`
- Event classes/templates: No reusable event class is declared; events are defined directly.
- Events record peer address, local address, tag, and release reason mapped through `MCTP_TRACE_KEY_*` enums.

## Control flow
MCTP routing/socket code emits acquire when a tag/key is obtained and release when timeout, reply, invalidation, close, or drop ends ownership.

## Dependencies
- Direct includes: `linux/tracepoint.h`, `trace/define_trace.h`
- Uses `linux/tracepoint.h`; release reason enums are defined in this header for symbolic output.

## Integration points
Supports debugging MCTP tag allocation, request/reply matching, and socket lifecycle behavior.

## Risks
Address/tag fields are small but require bus/network context; missing acquire/release pairs suggest leaks or racing close paths.

## Test/build signals
Build validates MCTP tracepoint use; runtime signal is `events/mctp/*` during MCTP request/reply traffic.
