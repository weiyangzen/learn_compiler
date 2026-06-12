# Research: sources/linux/arch/powerpc/math-emu/fnabs.c

## Purpose
Forces the sign bit on in the raw double representation, implementing negative absolute value.

## Important APIs/Data Structures
`fnabs(u32 *frD, u32 *frB)` uses direct word copies and sets bit 31 of the high word. No soft-fp unpacking is performed.

## Control Flow
Control flow is straight-line: write the sign-forced high word, copy the low word, optionally print DEBUG state, return 0.

## Dependencies
Depends on basic types and the emulation dispatcher calling convention.

## Integration Points
Used by `math.c` for the `FNABS` opcode.

## Risks
As with the other raw-copy helpers, the implementation assumes the register image is already in architectural binary format. There is no exception reporting if future ISA variants ever require more nuanced NaN handling.

## Test/Build Signals
Built only in full emulation mode; no direct test here.
