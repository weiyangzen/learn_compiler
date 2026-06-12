# Research: sources/linux/arch/s390/kernel/trace.c

## Purpose
- Instantiates the s390 diagnose tracepoint and provides a recursion-safe helper for emitting diagnose trace events from low-level code.

## Important APIs and Data Structures
- `CREATE_TRACE_POINTS` with `<asm/trace/diag.h>` defines the `s390_diagnose` tracepoint instance.
- `trace_s390_diagnose_norecursion(int diag_nr)`: helper that avoids re-entering tracing while reporting DIAG events.
- Per-CPU `diagnose_trace_depth` tracks whether the current CPU is already inside this trace helper.

## Control Flow
- The helper bails out entirely when `CONFIG_LOCKDEP` is enabled to avoid lockdep recursion.
- Otherwise it disables local interrupts, checks/increments the per-CPU depth, emits `trace_s390_diagnose(diag_nr)` once, then decrements depth and restores interrupts.

## Dependencies
- Linux tracepoint infrastructure and the architecture tracepoint definition in `asm/trace/diag.h`.
- Per-CPU storage and local interrupt save/restore helpers.

## Integration Points
- `diag_stat` or DIAG wrapper paths can call `trace_s390_diagnose_norecursion()` to surface low-level diagnose usage to tracing tools.
- Exports the tracepoint symbol with `EXPORT_TRACEPOINT_SYMBOL(s390_diagnose)`.

## Risks
- The helper intentionally drops tracing when lockdep is enabled, so some debug builds will not observe these trace events.
- Any caller that expects nesting support beyond a simple depth guard would be mistaken; only one active emission per CPU is allowed.

## Test/Build Signals
- Build signals include generated tracepoint code from `CREATE_TRACE_POINTS`.
- Runtime validation comes from observing `s390_diagnose` trace events in tracing tools without recursion-related warnings.
