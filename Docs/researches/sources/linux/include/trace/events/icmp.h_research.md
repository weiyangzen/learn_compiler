# Research: sources/linux/include/trace/events/icmp.h

## Purpose
`icmp.h` defines an ICMP send tracepoint that records packet addresses, ports, lengths, and ICMP type/code.

## Important APIs/data structures
- `TRACE_SYSTEM` is `icmp`.
- Trace events: `icmp_send`
- Event classes/templates: No reusable event class is declared; events are defined directly.
- `icmp_send` captures skb address, ICMP type/code, IPv4 source/destination, source/destination ports, and UDP length where available.

## Control flow
ICMP code emits this when generating an ICMP response/error from an skb, after extracting network and transport header context.

## Dependencies
- Direct includes: `linux/icmp.h`, `linux/tracepoint.h`, `trace/define_trace.h`
- Includes `linux/icmp.h` and `linux/tracepoint.h`; depends on skb header layout at the call site.

## Integration points
Used by network diagnostics to see why ICMP messages are being emitted for traffic.

## Risks
Only IPv4 address arrays are captured here; malformed or unusual skb layout can limit field usefulness.

## Test/build signals
Compile signal is ICMP tracepoint compatibility; runtime signal is `events/icmp/icmp_send` when ICMP errors are generated.
