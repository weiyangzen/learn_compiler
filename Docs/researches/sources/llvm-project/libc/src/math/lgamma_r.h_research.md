# Research: sources/llvm-project/libc/src/math/lgamma_r.h

## Purpose
This header declares the LLVM libc `lgamma_r` entry point for computing log-gamma while reporting the sign through an out parameter. It provides the public implementation-layer prototype inside `LIBC_NAMESPACE_DECL` without embedding algorithmic code.

## Important APIs/Data Structures
Primary declaration(s): `double lgamma_r(double x, int *signp)`. The selected format is double; suffixes such as `f`, `f16`, `bf16`, `f128`, and `l` map the same operation family onto distinct ABI types.

## Control Flow
There is no runtime control flow in this header. Compile-time flow is limited to the include guard, inclusion of `src/__support/macros/config.h`, and namespace-scoped declaration exposure.

## Dependencies
Direct includes: `src/__support/macros/config.h`.

## Integration Points
The matching generic, target-specific, or support implementation includes this header to bind the exported symbol `lgamma_r` to the implementation selected by the libc build.

## Risks
Risk is concentrated in signature drift: return type, pointer qualifiers, or namespace changes here must match the implementation object and public header generation, especially for non-default formats such as `float16`, `bfloat16`, and `float128`.

## Test/Build Signals
Build signal is successful compilation of any entrypoint object that includes this header. Test signal should come from the corresponding function tests because this file itself contains declarations only.

