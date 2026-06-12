# Research: sources/linux/drivers/infiniband/hw/irdma/trace.c

## Purpose
`trace.c` instantiates the IRDMA connection-management tracepoints and supplies formatting helpers used by the tracepoint definitions. It translates IP addresses, iw_cm event enums, IRDMA CM event enums, and CM node states into stable strings for trace output.

## Important APIs and Data Structures
The file defines `CREATE_TRACE_POINTS` before including `trace.h`, which causes the tracepoint machinery from `trace_cm.h` to emit definitions rather than declarations. It exports `print_ip_addr`, `parse_iw_event_type`, `parse_cm_event_type`, and `parse_cm_state`.

`print_ip_addr` uses `struct trace_seq` and handles either IPv4 or IPv6 address arrays plus a port. The parse helpers switch over `enum iw_cm_event_type`, `enum irdma_cm_event_type`, and `enum irdma_cm_node_state` and return human-readable labels.

## Control Flow
Trace events call `__print_ip_addr`, which maps to `print_ip_addr`, during `TP_printk` formatting. The event/state parser helpers are invoked from tracepoint print expressions whenever a CM event or node state is recorded. Unknown enum values fall back to `"Unknown"` or `"Bad state"` strings rather than failing trace emission.

## Dependencies
The implementation depends on Linux trace infrastructure (`trace_seq` and the generated tracepoint include flow), byte-order helpers (`htonl`, `htons`), and CM enums provided through `trace.h` and `trace_cm.h`. It also relies on kernel `%pI4` and `%pI6` formatting behavior.

## Integration Points
The direct integration is `trace.h`, which includes `trace_cm.h`; `trace.c` is the single compilation unit that materializes those trace events. CM code elsewhere can call generated `trace_irdma_*` functions without linking duplicate tracepoint definitions because `CREATE_TRACE_POINTS` is isolated here.

## Risks
The function declaration in `trace_cm.h` spells the IPv4 parameter as `ivp4`, while the definition uses `ipv4`; this is harmless in C but can confuse readers. The port is passed through `htons` before `%d` formatting, so trace consumers should verify displayed port values against expected kernel trace conventions. New CM enum values need updates here or traces will degrade to generic fallback strings.

## Test/Build Signals
A successful kernel build of the IRDMA module validates that tracepoint generation happens once and that helper prototypes match. Runtime signals include enabled `irdma_cm` tracepoints producing readable IPv4/IPv6 addresses, recognized CM states, and sensible fallback strings for unexpected enum values.
