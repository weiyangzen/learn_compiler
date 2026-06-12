# Research: sources/linux/include/linux/trace_clock.h

## Purpose
This header declares timestamp sources used by the kernel tracing subsystem.

## Important APIs/data structures
- `trace_clock_local()` returns a local CPU-oriented trace timestamp.
- `trace_clock()` returns the default trace clock.
- `trace_clock_jiffies()` exposes a jiffies-derived clock.
- `trace_clock_global()` and `trace_clock_counter()` expose globally ordered or counter-style timestamps where implemented.

## Control flow
Tracing code selects one of these notrace clock functions when recording events. The functions themselves are implemented elsewhere; this header only publishes the prototypes and imports optional architecture trace-clock definitions.

## Dependencies
It includes compiler attributes, fixed-width types, and `asm/trace_clock.h` for architecture-specific trace-clock declarations or overrides.

## Integration points
It integrates with ftrace, trace events, ring-buffer timestamping, tracefs clock selection, and architecture-specific timing code.

## Risks
Clock semantics differ: local clocks may not be globally ordered, jiffies are coarse, and global clocks can be more expensive. The `notrace` attribute is important to avoid tracing recursion from timestamp collection.

## Test/build signals
Build signals include architecture headers providing compatible trace-clock support. Runtime signals include monotonic event ordering for selected clocks, acceptable overhead, and absence of recursion when tracing clock functions are called from trace paths.
