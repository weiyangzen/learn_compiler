# Research: sources/linux/arch/powerpc/platforms/cell/spufs/sputrace.h

## Purpose
- Defines tracepoints for `spufs` context/scheduler events.
- Supplies lightweight macros so scheduler and fault paths can emit named trace records without repeating boilerplate.

## Important APIs/Data Structures
- `TRACE_EVENT(spufs_context, ...)`: records an event name string, owning thread TID, and SPU number.
- Convenience macros `spu_context_trace(name, ctx, spu)` and `spu_context_nospu_trace(name, ctx)`.

## Control Flow
- Macro expansion turns call sites into `trace_spufs_context(...)` invocations, passing the stringified event name plus the current context/SPU identifiers.
- `TRACE_INCLUDE_PATH` and `TRACE_INCLUDE_FILE` configure trace generation for this local header.

## Dependencies
- Depends on Linux tracepoint infrastructure and `__stringify`.
- The `CREATE_TRACE_POINTS` definition in `sched.c` causes actual tracepoint storage/code generation from this header.

## Integration Points
- `context.c`, `file.c`, and especially `sched.c` use these macros to instrument binds, unbinds, waits, page-fault mmap transitions, and scheduling events.
- Trace consumers can correlate SPU scheduling behavior without modifying functional code.

## Risks
- Tracepoint signatures must remain in sync with call-site expectations; changing field types or macro shapes is subsystem-wide.
- Event names are stringified macro identifiers, so refactors that rename call-site markers change trace output format.

## Test/Build Signals
- Included directly by several files; `sched.c` defines `CREATE_TRACE_POINTS`, which is the build-time signal that trace code is emitted.
- Runtime tracing availability for `spufs_context` is the observable signal that this header integrated correctly.
