# Research: sources/llvm-project/compiler-rt/lib/builtins/int_div_impl.inc

## Purpose
Reusable integer division/remainder implementation template for compiler-rt signed and unsigned integer libcalls.

## Important APIs/Data Structures
Defines `clz(a)`, static inline `__udivXi3`, `__umodXi3`, and conditionally `__divXi3`/`__modXi3` when `COMPUTE_UDIV` or `ASSIGN_UMOD` are provided. The includer supplies `fixint_t` and `fixuint_t`.

## Control Flow
Unsigned division normalizes divisor/dividend using leading-zero counts, handles `n < d` and `d == 1`, then performs branchless restoring division using carry and subtract masks. Modulus shares the same loop but returns the final remainder. Signed helpers take absolute values branchlessly, call the unsigned operation, and restore quotient or remainder sign.

## Dependencies
Depends on compiler CLZ builtins and `int_lib.h` types/macros supplied by the includer. Some signed modulus wrappers call external `__udivmod*` helpers through `ASSIGN_UMOD`.

## Integration Points
Included by concrete division and modulus builtins for 32-, 64-, and 128-bit integer types.

## Risks
Division by zero is explicitly unspecified and follows target/runtime behavior. Correctness relies on two's-complement arithmetic and arithmetic right shift assumptions from `int_lib.h`. Shift counts are carefully bounded but depend on CLZ behavior for nonzero values.

## Test/Build Signals
Build signal is wrapper compilation for each integer width. Tests should cover divisor larger than dividend, divisor one, exact division, remainders, negative signed combinations, min-int cases, and division-by-zero target expectations.
