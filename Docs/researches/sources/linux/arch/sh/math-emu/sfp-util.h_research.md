# Research: sources/linux/arch/sh/math-emu/sfp-util.h

## Purpose
- Provides SH-specific soft-fp utility macros and type/bit manipulation helpers used by the math emulator.

## Important APIs/Data Structures
- Important interfaces are the macro definitions that bridge SH register/word conventions into the generic soft-fp implementation.

## Control Flow
- There is no runtime control flow in the usual sense; compile-time macro expansion specializes the generic soft-fp core for SH data layout and exception handling.

## Dependencies
- Depends on generic soft-fp headers and on the exact expectations of `math.c`.

## Integration Points
- Included by the math emulator to parameterize soft floating-point operations.

## Risks
- Header-level ABI mismatches are subtle and can distort every emulated FP result.

## Test/Build Signals
- File size is 69 lines, which is a rough signal of maintenance complexity and review surface.
- Build success of `math.c` is the immediate signal; deeper validation requires emulator correctness tests.
