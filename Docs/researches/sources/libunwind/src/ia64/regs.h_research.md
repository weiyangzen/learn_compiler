# Research: sources/libunwind/src/ia64/regs.h

## Purpose
- This header provides the IA-64 register-rotation helpers needed to interpret rotating general and floating-point registers in the presence of software pipelining.
- It encapsulates the arithmetic that maps logical rotating-register numbers to their physical saved-register counterparts.

## Important APIs/Data Structures
- The two key helpers are `rotate_gr(struct cursor *c, int reg)` and `rotate_fr(struct cursor *c, int reg)`.
- Both functions use fields from the cursor's current CFM value to extract the rotate-base state (`rrb.gr`, `rrb.fr`, and `sor`) and compute the correct physical register number.

## Control Flow
- `rotate_gr()` checks whether a general register is part of the rotating partition, applies `rrb.gr` when needed, and wraps around the partition size when the rotated result crosses the partition limit.
- `rotate_fr()` leaves low FP registers untouched, otherwise adds `rrb.fr` and wraps rotating FP registers within the `[32,127]` partition.

## Dependencies
- The header depends on `unwind_i.h` for the cursor definition, debug logging, and CFM field interpretation.
- It assumes the IA-64 meaning of CFM bitfields remains stable, because the helpers decode rotation state directly from those bits.

## Integration Points
- Save-location lookup and FP-register access call these helpers before resolving stacked or rotating registers to concrete locations.
- By isolating the rotation arithmetic here, the backend keeps the register-number transformations consistent across multiple files.

## Risks
- Rotation bugs are easy to hide because they affect only functions using rotating registers, which are relatively specialized workloads.
- Since these are inline helpers, a broken update can silently change behavior in multiple translation units at once.

## Test/Build Signals
- The build signal is successful inclusion anywhere rotating-register access is needed.
- A runtime signal is correct unwinding through software-pipelined IA-64 functions where rotating registers are actually live.
