# Research: sources/linux/arch/powerpc/math-emu/fabs.c

## Purpose
Clears the sign bit of a software-emulated double and leaves the payload unchanged, implementing absolute value without soft-fp arithmetic.

## Important APIs/Data Structures
`fabs(u32 *frD, u32 *frB)` copies two 32-bit words and masks bit 31 of the high word. The data model is the raw in-memory double represented as two `u32` words.

## Control Flow
The function performs a direct two-word copy with one mask operation and then returns success. There is no exception, rounding, or memory-fault path beyond the surrounding trap machinery.

## Dependencies
Depends only on basic kernel types and the calling convention established by `math.c`.

## Integration Points
Reached from `do_mathemu()` when opcode decode selects `FABS`.

## Risks
Because it bypasses soft-fp unpack/pack, correctness relies on the raw word layout always matching the expected double format. It also assumes any FPSCR side effects are intentionally absent.

## Test/Build Signals
Built only when full math emulation is enabled. No dedicated self-test is present in the listed files.
