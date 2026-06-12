# Research: sources/linux/tools/verification/rvgen/rvgen/templates/ltl2k/trace.h

## Purpose
Trace-event header template for LTL generated monitors.

## Important APIs/data structures
Provides monitor class placeholders and tracepoint argument skeletons for event/error reporting.

Observed top-level signals: no additional top-level symbols beyond the file role.

## Control flow
`generator.Monitor.fill_trace_h()` replaces placeholders and writes `<model>_trace.h`.

## Dependencies
Depends on Linux trace event macros and rvgen monitor class names.

## Integration points
Included through generated monitor source and optionally kernel `rv_trace.h`.

## Risks
Trace event arguments must match the monitor class and any generated call sites.

## Test/build signals
Trace header preprocessing during kernel build validates the generated declarations.
