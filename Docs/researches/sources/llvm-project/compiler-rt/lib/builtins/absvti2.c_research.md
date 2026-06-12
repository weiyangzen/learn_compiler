# Research: sources/llvm-project/compiler-rt/lib/builtins/absvti2.c

## Purpose
Implements the trapping absolute-value builtin for signed 128-bit integers. It provides the libgcc-compatible `__absvti2` helper used when the compiler must emit an overflow-checking absolute value rather than inline arithmetic.

## Important APIs/Data Structures
Exports `COMPILER_RT_ABI ti_int __absvti2(ti_int a)`. It uses integer typedefs and `compilerrt_abort()` from `int_lib.h`; the key boundary value is the minimum signed integer, where negation would overflow. It is guarded by `CRT_HAS_128BIT` on targets with `ti_int` support.

## Control Flow
The function checks whether `a` is the signed minimum by comparing against `1 << (N - 1)`. On that single overflow case it calls `compilerrt_abort()`. Otherwise it returns `-a` for negative inputs and `a` unchanged for nonnegative inputs.

## Dependencies
Includes `int_lib.h` for ABI decoration, fixed-width machine-mode aliases, and abort handling. The 128-bit variant additionally depends on compiler support exposed through `CRT_HAS_128BIT`.

## Integration Points
Integrated through compiler lowering for checked absolute value and through the libgcc ABI symbol namespace. Other runtime files do not call these directly in this subset, but generated user code may link them.

## Risks
The main risk is exact overflow detection: missing the signed-minimum case would invoke undefined behavior or return an invalid result. The 128-bit file must disappear cleanly on targets without `ti_int` support.

## Test/Build Signals
Builds as a small C builtin selected by the generic builtins list; tests should cover positive, negative, zero, and signed-minimum abort behavior for the relevant width.
