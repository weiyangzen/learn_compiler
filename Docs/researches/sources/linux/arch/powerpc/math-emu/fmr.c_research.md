# Research: sources/linux/arch/powerpc/math-emu/fmr.c

## Purpose
Implements floating-point register move by copying the raw 64-bit software double image from source to destination.

## Important APIs/Data Structures
`fmr(u32 *frD, u32 *frB)` is a raw two-word copy helper with no soft-fp state. The important data structure is again the in-memory two-word double representation.

## Control Flow
Execution is linear: copy high word, copy low word, optionally emit DEBUG tracing, then return 0.

## Dependencies
Depends only on kernel integer types and the dispatcher contract from `math.c`.

## Integration Points
Selected by `do_mathemu()` for the `FMR` opcode.

## Risks
The helper does not touch FPSCR or canonicalize NaNs, so it is only correct because the instruction semantics are a pure register move.

## Test/Build Signals
Compiled into the full emulation set; no local test in this subset.
