# Research: sources/linux/arch/powerpc/math-emu/fneg.c

## Purpose
Implements floating-point negate by toggling the sign bit of the raw double register image.

## Important APIs/Data Structures
`fneg(u32 *frD, u32 *frB)` XORs the high word with `0x80000000` and copies the low word unchanged.

## Control Flow
The function performs one XOR, one copy, optional DEBUG logging, and returns 0.

## Dependencies
Depends on kernel integer types and the dispatcher interface.

## Integration Points
Reached from `math.c` when the trapped opcode is `FNEG`.

## Risks
The helper intentionally avoids soft-fp canonicalization, so it preserves payload bits exactly; that is correct for the architectural move/negate behavior but easy to misread as incomplete emulation.

## Test/Build Signals
Normal build participation through the full emulation object list; no local tests.
