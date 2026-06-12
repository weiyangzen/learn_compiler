# Research: sources/llvm-project/libc/fuzzing/math/math_differential_fuzz.cpp

## Purpose
Differentially fuzzes many LLVM libc math functions against the platform C library equivalents.

## Important APIs/data structures
Uses the differential helper templates for single-input, two-input, side-effect, and `remquo` functions. Includes LLVM libc and system versions of ceil, floor, round, trunc, logb, hypotf, remainder, fdim, sqrt, frexp, modf, ldexp, and remquo families.

## Control flow
`LLVMFuzzerTestOneInput` passes the same input buffer to each helper in sequence. Each helper decides whether enough bytes exist and traps on mismatched return values or side-effect outputs.

## Dependencies
Depends on helper headers in `fuzzing/math`, many `src/math/*` headers, system `<math.h>`, and exact comparison semantics from `Compare.h`.

## Integration points
Registered as `math_differential_fuzz` and depends on the broad math target set listed in CMake.

## Risks
Comparing against the host C library can encode platform-specific behavior rather than a pure standard reference. Exact bit comparison may flag legitimate implementation differences for NaNs, signed zeros, and long double formats.

## Test/build signals
Fuzzer execution traps when LLVM libc diverges from the host library under the helper comparison rules.
