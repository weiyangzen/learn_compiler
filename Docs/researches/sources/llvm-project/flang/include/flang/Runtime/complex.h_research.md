# Research: sources/llvm-project/flang/include/flang/Runtime/complex.h

## Purpose
Provides a unified namespace for complex number support in the runtime, abstracting over standard C++ complex and CUDA libc++ complex implementations.

## Important APIs/Data Structures
- Namespace `Fortran::runtime::rtcmplx`.
- Imports `complex` and `conj` from either `cuda::std` or `std`.
- Selection is controlled by `RT_USE_LIBCUDACXX` and `RT_DEVICE_COMPILATION`.

## Control Flow
There is no runtime control flow. Preprocessor selection chooses the complex implementation at compile time.

## Dependencies
Includes `flang/Common/api-attrs.h`; includes `<cuda/std/complex>` in CUDA libc++ mode or `<complex>` otherwise.

## Integration Points
Used by `cpp-type.h`, reductions, MATMUL, numeric operations, and any runtime code that needs complex types while staying usable in device builds.

## Risks
The selected complex implementation must be ABI- and feature-compatible with runtime expectations. Device compilation paths need CUDA headers and must avoid unsupported host-only standard library features.

## Test/Build Signals
Builds should compile host and device configurations with complex operations. Runtime tests should cover complex kind mapping, conjugation-dependent reductions such as `DOT_PRODUCT`, and mixed real/complex MATMUL paths.
