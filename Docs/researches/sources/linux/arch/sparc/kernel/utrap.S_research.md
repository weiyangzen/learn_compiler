# Research: sources/linux/arch/sparc/kernel/utrap.S

## Purpose
This file implements SPARC64 user trap dispatch, forwarding software user traps either to a registered per-thread user trap handler or to the generic bad-trap path.

## Important APIs/Data Structures
- Exported entry: `utrap_trap`.
- Uses thread-info field `TI_UTRAPS`, which points to a table of user trap handlers.
- Fallback path calls `bad_trap()` through the standard trap-entry frame setup.

## Control Flow
- On trap entry, it loads the current thread's utrap table pointer.
- If no utrap table is registered, it enters the normal trap frame path, calls `bad_trap()`, and returns through `rtrap`.
- If a table exists, it indexes by trap level, loads the handler address, creates a save frame, adjusts `%tstate` to the saved `%cwp`, sets `%tnpc` to the user handler, and executes `done` to resume in user mode.

## Dependencies
- Depends on thread-info offsets, trap-entry labels `etrap`/`rtrap`, and `bad_trap()` from `traps_64.c`.
- Assumes SPARC trap-state semantics for `%tpc/%tnpc/%tstate`.

## Integration Points
- Reached from `TRAP_UTRAP(...)` slots in `ttable_64.S`.
- User-level libraries or runtimes that install utrap handlers indirectly rely on `TI_UTRAPS` having the expected layout.

## Risks
- Incorrect `%tstate` rewriting would resume user mode with the wrong register window.
- No validation of the target handler is visible here; correctness depends on upstream utrap registration code.

## Test/Build Signals
- Very small assembly surface: build failures will show quickly if thread-info offsets or trap labels drift.
- Dedicated trap-table wiring in `ttable_64.S` is the main integration signal.

