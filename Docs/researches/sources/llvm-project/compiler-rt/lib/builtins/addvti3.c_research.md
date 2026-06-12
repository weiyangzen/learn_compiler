# Research: sources/llvm-project/compiler-rt/lib/builtins/addvti3.c

## Purpose
Implements trapping signed addition for 128-bit integers via the libgcc-compatible `__addvti3` builtin.

## Important APIs/Data Structures
Exports `COMPILER_RT_ABI ti_int __addvti3(ti_int a, ti_int b)`. Uses `int_lib.h` typedefs and `compilerrt_abort()`; overflow is detected from operand signs and result sign. It is conditionally compiled under `CRT_HAS_128BIT`.

## Control Flow
The function computes `a + b`, then checks whether both operands had the same sign and the result has the opposite sign. If so it aborts; otherwise it returns the sum.

## Dependencies
Depends on `int_lib.h` for machine-mode integer aliases and runtime abort decoration. The 128-bit file depends on `CRT_HAS_128BIT`.

## Integration Points
Linked when compiler-generated code needs checked signed addition. It sits alongside the trapping abs/sub/mul builtins described by the builtins README.

## Risks
The important risk is avoiding undefined behavior while detecting overflow; this implementation relies on the compiler-rt pattern for wrapping arithmetic in these low-level builtins. Sign-bit width and 128-bit availability must match the typedef.

## Test/Build Signals
Tests should cover positive overflow, negative overflow, mixed-sign non-overflow, boundary values, and normal sums. Build signals include target support for the selected integer width.
