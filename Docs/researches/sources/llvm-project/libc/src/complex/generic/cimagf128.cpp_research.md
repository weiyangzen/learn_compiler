# Research: sources/llvm-project/libc/src/complex/generic/cimagf128.cpp

## Purpose
Implements the `cimagf128` imaginary component extraction entrypoint for its complex floating type.

## Important APIs/Data Structures
- Exported functions: `float128 cimagf128(cfloat128 x)`.
- Exports `LLVM_LIBC_FUNCTION` `cimagf128` and delegates to support helpers such as `cpp::bit_cast`, `conjugate`, or `project` depending on the operation.

## Control Flow
The function body is a straight-line wrapper: accept the complex input, call the selected support helper or representation extraction, and return the scalar or complex result.

## Dependencies
- Includes: `src/complex/cimagf128.h`, `src/__support/CPP/bit.h`, `src/__support/common.h`, `src/__support/complex_type.h`.
- Notable helper references: `LIBC_NAMESPACE_DECL`, `LLVM_LIBC_FUNCTION`, `cpp::bit_cast`.

## Integration Points
It is built by `src/complex/generic/CMakeLists.txt` and surfaced through aliases from `src/complex/CMakeLists.txt`.

## Risks
- Main risks are ABI/signature drift from public headers, missing build dependencies, and thin wrappers silently diverging from the support routine semantics they delegate to.

## Test/Build Signals
- Build signal is successful compilation of the entrypoint object registered by the nearby CMake manifest.
- Runtime signal should come from libc unit tests or integration tests for the corresponding public API, especially boundary/error cases noted above.
