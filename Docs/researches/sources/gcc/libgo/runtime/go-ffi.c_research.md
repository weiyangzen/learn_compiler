# Research: sources/gcc/libgo/runtime/go-ffi.c

## Purpose
This file exposes libffi type objects and capability checks to Go runtime code when libgo is built with FFI support.

## Important APIs/Data Structures
The exported helpers include `go_ffi_type_pointer`, the signed/unsigned integer type accessors, floating-point accessors, complex-type accessors, `go_ffi_type_void`, and `go_ffi_supports_complex`. All of them return pointers to libffi’s `ffi_type` objects.

## Control Flow
Each accessor is a tiny wrapper returning the address of a corresponding libffi global type descriptor. The complex helpers gate on `FFI_TARGET_HAS_COMPLEX_TYPE` and abort when complex support is unavailable, while the whole file disappears when `USE_LIBFFI` is not defined.

## Dependencies
It depends on libffi headers and build-time feature macros, plus runtime symbol names that the Go side expects via `__asm__` aliases.

## Integration Points
These functions are consumed by Go reflection and finalizer support that need to synthesize libffi call interfaces from Go type metadata. They complement the higher-level call bridge in `go-reflect-call.c`.

## Risks
This file is pure glue, but it is tightly coupled to libffi’s ABI and feature macros. If symbol naming or type availability changes in libffi, the runtime’s FFI bridge will fail in ways that are only visible on affected platforms.

## Test/Build Signals
Validation is mostly indirect: successful libgo/runtime build for supported targets plus runtime tests that exercise the exported symbol or startup path.
