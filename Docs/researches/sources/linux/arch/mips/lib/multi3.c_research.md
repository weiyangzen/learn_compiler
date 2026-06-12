# Research: sources/linux/arch/mips/lib/multi3.c

## Purpose
- Provides a MIPSr6-specific kernel implementation of the compiler intrinsic `__multi3` for 128-bit multiplication on older GCC versions.

## Important APIs/Data Structures
- Internal helpers `dmulu()` and `dmuhu()` expose low and high halves of 64-bit multiply results.
- `__multi3(ti_type a, ti_type b)` is exported when the guarded configuration matches.

## Control Flow
- The implementation decomposes each 128-bit operand into `TWunion` low/high halves, multiplies the cross terms, and constructs the low 128 bits of the product.
- The whole file is compiled only on 64-bit MIPSr6 with GCC earlier than 10.

## Dependencies
- Depends on `libgcc.h` type unions and configuration guards `CONFIG_64BIT`, `CONFIG_CPU_MIPSR6`, and compiler version checks.

## Integration Points
- Satisfies a code-generation gap in GCC 9 and older, preventing compiler-emitted `__multi3` calls from going unresolved or using a suboptimal sequence.

## Risks
- This is narrow but correctness-critical arithmetic glue; any error would surface as silent miscalculation in code that the compiler lowered into `__multi3`.

## Test/Build Signals
- The main signal is successful linking and correct arithmetic behavior on the specific compiler/CPU configuration this workaround targets.
