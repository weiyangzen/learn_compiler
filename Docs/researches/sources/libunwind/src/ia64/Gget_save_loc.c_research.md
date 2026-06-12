# Research: sources/libunwind/src/ia64/Gget_save_loc.c

## Purpose
- This file answers the question 'where is register X saved for the frame described by this cursor?' by translating IA-64 unwind state into `unw_save_loc_t` records.
- It exposes the backend's location model to callers that need explicit save slots rather than only next-frame stepping.

## Important APIs/Data Structures
- The exported entry point is `unw_get_save_loc(unw_cursor_t *cursor, int reg, unw_save_loc_t *sloc)`.
- Important helpers and data structures are the cursor's `loc[]` array, `cfm_loc`, `nat_bitnr[]`, `ia64_get_stacked()`, `ia64_scratch_loc()`, and the rotation helpers from `regs.h`.
- The output contract is `UNW_SLT_NONE`, `UNW_SLT_REG`, or `UNW_SLT_MEMORY`, plus an optional NaT-bit number in `sloc->extra.nat_bitnr`.

## Control Flow
- The function starts with a null location and switches over the requested register number, handling preserved integer, floating-point, branch, application, and NaT registers from fixed cursor slots.
- For stacked general registers and their NaT bits it rotates the logical register number with `rotate_gr()` and queries the register backing store through `ia64_get_stacked()`.
- For scratch registers and rotating floating-point registers it uses `ia64_scratch_loc()`, then converts the resulting IA-64 location encoding into the public save-location representation.

## Dependencies
- The implementation depends on `rse.h`, `offsets.h`, and `regs.h` because stacked-register lookup and register rotation are IA-64 specific.
- It also depends on the cursor having already been populated by save-location discovery so `loc[]`, `cfm_loc`, and NaT metadata reflect the current frame.

## Integration Points
- Callers use this API after `unw_step()` or related cursor setup to inspect how preserved state was saved without re-parsing unwind tables themselves.
- The file integrates tightly with `Gscript.c`, `Gparser.c`, and `Gregs.c` because they are responsible for establishing the cursor locations that this function merely exposes.

## Risks
- The switch is architecture-dense and mixes stacked, rotating, scratch, and signal-frame cases, so any register-numbering drift would break specific locations without obvious compile failures.
- NaT handling is especially subtle because the save location may be the integer register's memory slot, a separate NaT bit container, or an FP NaTVal encoding.

## Test/Build Signals
- A useful runtime signal is that preserved registers return concrete save locations while known-unsaved scratch cases produce `UNW_SLT_NONE` rather than errors.
- There are no file-local build probes beyond compilation; confidence depends on end-to-end unwinding tests that inspect saved-register metadata.
