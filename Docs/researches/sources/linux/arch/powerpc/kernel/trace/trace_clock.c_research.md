# Research: sources/linux/arch/powerpc/kernel/trace/trace_clock.c

## Purpose
Provides the PowerPC tracing clock implementation by exposing the raw hardware timebase as the tracing timestamp source.

## Important APIs/data structures
- `u64 notrace trace_clock_ppc_tb(void)`: returns `get_tb()`.

## Control flow
- Single-step function that reads the current timebase register and returns it without instrumentation.

## Dependencies
- `get_tb()` from `asm/time.h`.
- Trace clock declaration from `asm/trace_clock.h`.

## Integration points
- Used by the tracing subsystem as an architecture-specific high-resolution clock source.

## Risks
- Consumers must interpret raw TB units correctly; this file deliberately does no scaling.
- Assumes the timebase is reliable enough for tracing on the running platform.

## Test/build signals
- Build signals:
  tiny tracing helper, built only when tracing is enabled via the trace makefile.
- Useful validation:
  trace timestamps advance monotonically and correlate with the architecture TB frequency.
