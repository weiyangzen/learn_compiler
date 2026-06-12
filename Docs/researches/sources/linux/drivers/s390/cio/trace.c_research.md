# Research: sources/linux/drivers/s390/cio/trace.c

## Purpose
`trace.c` instantiates and exports tracepoints for the s390 CIO layer.

## Important APIs and Data Structures
- Defines `CREATE_TRACE_POINTS` before including `trace.h`.
- Exports tracepoint symbols for low-level CIO instructions including `s390_cio_stsch`, `msch`, `tsch`, `tpi`, `ssch`, `csch`, `hsch`, `xsch`, `rsch`, and `chsc`.

## Control Flow
- There is no runtime logic beyond tracepoint instantiation and symbol export.
- Low-level wrappers in `ioasm.c` call the generated `trace_s390_cio_*` functions.

## Dependencies
- Depends on `trace.h` for event declarations and Linux tracepoint generation.
- Must be compiled once with `CREATE_TRACE_POINTS` to generate storage for the tracepoints.

## Integration Points
- Makes CIO tracepoints available to modules and tracing tools.
- Supports diagnostics for subchannel instructions, interrupts, adapter interrupts, and CRWs declared in `trace.h`.

## Risks
- Export list must stay aligned with trace events that external modules need.
- Missing exports can break module users even if in-tree callers compile.

## Test/Build Signals
- Build should verify tracepoint generation does not duplicate definitions.
- Runtime validation is enabling the `s390:*cio*` trace events and observing events from `ioasm.c` instruction wrappers.
