# Research: sources/linux/arch/sparc/kernel/helpers.S

## Purpose
Provides a small set of SPARC64 assembly helpers for register-window flushing, stack-trace preparation, and retrieving the hardware CPU id.

## Important APIs/Data Structures
- Exports `__flushw_user`, `stack_trace_flush`, and `real_hard_smp_processor_id` (plus `hard_smp_processor_id` under SMP).
- Uses privileged window-state registers `%otherwin`, `%cwp`, and `%canrestore`.
- Writes saved frame slots `RW_V9_I6` and `RW_V9_I7` during stack-trace preparation.

## Control Flow
- `__flushw_user` repeatedly `save`s until no deferred user windows remain, then `restore`s back out.
- `stack_trace_flush` temporarily enables interrupts in `%pstate`, walks restorable windows by changing `%cwp`, and stores `%fp/%i7` into each frame so later stack walking can avoid a full `flushw`.
- CPU-id helper expands to `__GET_CPUID` and returns immediately.

## Dependencies
- Depends on SPARC64 register-window semantics and frame-layout macros.
- Shared with stack tracing, IRQ setup, and SMP code.

## Integration Points
- `real_hard_smp_processor_id` is used by IRQ and SMP bootstrap paths.
- `stack_trace_flush` supports diagnostics and backtraces without forcing a global register-window flush.

## Risks
- Window-manipulation helpers are sensitive to live processor state and privileged register semantics.
- `stack_trace_flush` temporarily changes `%cwp` and `%pstate`; misuse outside expected contexts would be dangerous.

## Test/Build Signals
- Build signal is successful export of the helper symbols.
- Runtime signals include reliable CPU id discovery and usable stack traces on live systems with active register windows.
