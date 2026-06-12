# Research: sources/linux/tools/verification/rvgen/rvgen/templates/dot2k/trace.h

## Purpose
Trace-event header template for DOT-generated runtime-verification monitor events.

## Important APIs/data structures
Supplies tracepoint event skeleton placeholders for normal events, errors, and error environment fields.

Observed top-level signals: no additional top-level symbols beyond the file role.

## Control flow
The generator substitutes class-specific event arguments into the trace event definitions.

## Dependencies
Relies on Linux trace event macro conventions and generated monitor class information.

## Integration points
Included by the generated monitor and by `rv_trace.h` when the monitor is enabled.

## Risks
Tracepoint macro syntax is fragile; mismatched fields or prototypes break kernel trace header generation.

## Test/build signals
Build validates via trace event preprocessing and generated monitor compilation.
