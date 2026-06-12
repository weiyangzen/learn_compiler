# Research: sources/llvm-project/flang/include/flang/Runtime/CUDA/init.h

## Purpose

This header declares the CUDA Fortran runtime initialization entry point.

## Important APIs/data structures

- `CUFInit` is an `extern "C"` runtime entry point decorated with `RTDECL`.

## Control flow

Generated startup code or runtime initialization paths call `CUFInit` before CUDA Fortran runtime services are used. The implementation is expected to initialize runtime-side CUDA state and supporting registrations.

## Dependencies

The header includes `flang/Runtime/entry-names.h` for symbol decoration and exposes a C ABI declaration.

## Integration points

- CUDA Fortran generated code can call `CUFInit` without C++ name mangling.
- Initialization likely precedes allocator registration, module registration, stream setup, and descriptor operations.

## Risks

- Missing initialization can leave allocator, stream, or module state unset.
- Repeated initialization behavior must be defined by the implementation even though the header does not specify idempotency.
- The header is intentionally minimal, so callers must know when initialization is required from runtime conventions.

## Test/build signals

Tests should verify CUDA Fortran programs link with `CUFInit`, call it before other runtime services, and tolerate the expected initialization ordering in generated code.
