# Research: sources/llvm-project/libc/src/complex/cimagf128.h

## Purpose
Declares the `cimagf128` complex math entrypoint for the type encoded in the filename suffix.

## Important APIs/Data Structures
- Declarations: `float128 cimagf128(cfloat128 x)`.
- The important API is the namespace-scoped `cimagf128` prototype using a C `_Complex` parameter and either a scalar or `_Complex` return type.

## Control Flow
There is no runtime control flow; this header provides the guarded declaration consumed by the generic implementation and libc header generation.

## Dependencies
- Includes: `src/__support/macros/config.h`, `src/__support/macros/properties/complex_types.h`, `src/__support/macros/properties/types.h`.
- Notable helper references: `LIBC_NAMESPACE_DECL`.

## Integration Points
The matching generic `.cpp` supplies behavior, and the complex CMake files register or alias the entrypoint.

## Risks
- Main risks are ABI/signature drift from public headers, missing build dependencies, and thin wrappers silently diverging from the support routine semantics they delegate to.

## Test/Build Signals
- Build signal is successful inclusion by the matching implementation and public header generation without duplicate or mismatched declarations.
- Runtime signal should come from libc unit tests or integration tests for the corresponding public API, especially boundary/error cases noted above.
