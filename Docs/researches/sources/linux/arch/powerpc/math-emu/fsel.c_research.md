# Research: sources/linux/arch/powerpc/math-emu/fsel.c

## Purpose
Implements the PowerPC floating select instruction by inspecting the sign/class of A and then copying either the B or C raw register image.

## Important APIs/Data Structures
Important pieces are `FP_UNPACK_DP(A, frA)` for interpreting the selector operand and raw `u32[2]` copies from either `frB` or `frC` into `frD`.

## Control Flow
The helper unpacks A, then chooses B when A is NaN or negative non-zero, otherwise chooses C. It copies the chosen raw 64-bit payload directly and returns 0.

## Dependencies
Depends on soft-fp double unpacking for classification and on the dispatcher to provide correctly typed pointers.

## Integration Points
Reached from `math.c` for `FSEL`.

## Risks
The NaN/negative selection rule is easy to misread, and because B/C are copied raw there is no canonicalization of payload bits. Any change here should be verified against the ISA pseudocode, not just against intuition.

## Test/Build Signals
Compiled only with full emulation.
