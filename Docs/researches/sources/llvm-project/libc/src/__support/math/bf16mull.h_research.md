# Research: sources/llvm-project/libc/src/__support/math/bf16mull.h

## Purpose
Provides the bfloat16-returning multiplication wrapper for long double operands. The header is intentionally thin and delegates IEEE behavior and rounding to fputil generic arithmetic.

## Important APIs/Data Structures
Exports `LIBC_INLINE bfloat16 bf16mull(long double x, long double y)`, returning the result of `fputil::generic::mul<bfloat16>`. The key data type is `bfloat16`.

## Control Flow
There is no local branching. Inputs are forwarded directly to `fputil::generic::mul<bfloat16>`, which performs the arithmetic and final conversion to bfloat16.

## Dependencies
Depends on `bfloat16`, the relevant fputil generic arithmetic or FMA header, and config macros.

## Integration Points
This header is one typed entry in the LLVM libc support matrix for operations that return bfloat16 from wider operands. Public wrappers can include it to implement `bf16mull`.

## Risks
Local risk is low because the file is a direct delegation. Behavioral risk lives in the shared fputil arithmetic helper, type availability, and correct exception/rounding propagation for the source operand type.

## Test/Build Signals
Build signals are successful inclusion for the source type and bfloat16 support. Test signals should exercise normal values, signed zeros, infinities, NaNs, overflow/underflow, and rounding for `bf16mull`.
