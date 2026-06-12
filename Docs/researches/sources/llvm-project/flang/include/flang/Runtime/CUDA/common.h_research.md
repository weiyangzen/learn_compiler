# Research: sources/llvm-project/flang/include/flang/Runtime/CUDA/common.h

## Purpose

This header defines shared CUDA Fortran runtime constants for memory and transfer modes, plus macros that report CUDA API failures through the Fortran runtime terminator.

## Important APIs/data structures

- Memory type constants: `kMemTypeDevice`, `kMemTypeManaged`, `kMemTypeUnified`, and `kMemTypePinned`.
- Transfer mode constants: `kHostToDevice`, `kDeviceToHost`, and `kDeviceToDevice`.
- `CUDA_REPORT_IF_ERROR(expr)` evaluates a CUDA expression and crashes with the expression text and CUDA error name if it fails.
- `CUDA_REPORT_IF_ERROR_LOC(expr, file, line)` is the source-location-aware version for generated-code or user-location diagnostics.

## Control flow

Runtime implementations wrap CUDA calls with the reporting macros. On `cudaSuccess`, the lambda returns. On failure, it obtains the CUDA error name, constructs `Fortran::runtime::Terminator`, and calls `Crash` with the failed expression and error name.

## Dependencies

The header includes descriptor constants and entry-name macros, and assumes CUDA runtime symbols such as `cudaError_t`, `cudaSuccess`, and `cudaGetErrorName` are visible at macro expansion sites. It also relies on `Fortran::runtime::Terminator` being available in implementation contexts.

## Integration points

- CUDA runtime implementation files use these constants to dispatch allocation and copy modes.
- Error macros standardize failure handling across allocator, memory, descriptor, registration, kernel, and stream code.
- Source-location macro integrates with runtime APIs that carry `sourceFile` and `sourceLine`.

## Risks

- The macros require CUDA and terminator declarations in the including translation unit; include order matters.
- They crash on failure rather than returning status, so they are unsuitable for APIs that must implement recoverable STAT behavior unless used carefully.
- The second macro names lambda parameters `sourceFile` and `sourceLine`, matching call-site variable expectations.

## Test/build signals

Build signals include successful CUDA runtime compilation with the macro include order. Runtime tests should trigger both successful CUDA calls and controlled failures that verify source-location reporting and error-name fallback.
