# Research: sources/linux/tools/verification/rvgen/rvgen/templates/dot2k/trace_hybrid.h

## Purpose
Hybrid trace-event header template for DOT monitors that need both standard monitor event data and extra environment context.

## Important APIs/data structures
Provides placeholders for monitor class and tracepoint argument skeletons, including environment-bearing error events.

Observed top-level signals: no additional top-level symbols beyond the file role.

## Control flow
Substitution expands the trace event declarations used by the generated monitor.

## Dependencies
Depends on Linux trace event macros and rvgen monitor class placeholders.

## Integration points
Used by dot2k-style backends when the monitor emits richer error diagnostics.

## Risks
Extra environment arguments must match both trace declaration and call sites.

## Test/build signals
Successful kernel trace header generation and no leftover placeholders are the primary checks.
