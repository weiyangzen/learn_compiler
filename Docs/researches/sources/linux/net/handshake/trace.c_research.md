# Research: sources/linux/net/handshake/trace.c

## Purpose
Instantiates tracepoints for transport security layer handshakes.

## Important APIs/Data Structures
- Defines `CREATE_TRACE_POINTS` before including `<trace/events/handshake.h>`.
- Includes socket, inet, netlink, and generic-netlink headers needed by trace event field definitions.

## Control Flow
No runtime control flow exists here. Compilation of this translation unit materializes the tracepoint definitions referenced throughout the handshake service and TLS alert code.

## Dependencies
- Trace event header `<trace/events/handshake.h>`.
- Internal handshake definitions for tracepoint arguments.
- Kernel tracing infrastructure.

## Integration Points
- Trace calls in `alert.c`, `netlink.c`, and `request.c` link to definitions instantiated here.
- Included by the handshake object list in `Makefile`.

## Risks
- Only one C file may define `CREATE_TRACE_POINTS` for the handshake trace header; duplicate definitions would fail linkage.
- Trace event header changes can require include dependency updates here.

## Test/Build Signals
- Link success confirms a single tracepoint definition unit.
- Runtime tracing can observe submit, accept, done, cancel, destructor, and TLS alert events.
