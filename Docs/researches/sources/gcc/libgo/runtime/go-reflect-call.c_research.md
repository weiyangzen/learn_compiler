# Research: sources/gcc/libgo/runtime/go-reflect-call.c

## Purpose
This file implements the C side of reflective function invocation for libgo, using libffi when available.

## Important APIs/Data Structures
Key pieces are `go_results_size`, `go_set_results`, the Go-implemented `ffiFuncToCIF`, and the exported `reflect_call`. It works with runtime type metadata such as `struct functype`, `struct _type`, and `FuncVal`, plus libffi’s `ffi_cif` and `ffi_arg` types.

## Control Flow
When FFI support is enabled, `reflect_call` asserts the target is a function type, asks Go code to populate an `ffi_cif`, allocates a temporary result buffer sized by `go_results_size`, performs the call via `ffi_call_go`, then copies and de-packs result values back into Go-visible storage with `go_set_results`. Without libffi, the alternate definition immediately throws a runtime error explaining that `reflect.Call` and `runtime.SetFinalizer` are unsupported.

## Dependencies
It depends on runtime type metadata, `go-assert.h`, malloc/free, and libffi with `FFI_GO_CLOSURES` enabled for the real implementation.

## Integration Points
This is a critical piece of Go reflection and finalizer support in libgo, bridging dynamic Go type information into an actual foreign call interface that C/libffi can execute.

## Risks
Dynamic calling is one of the most ABI-sensitive runtime features. Result packing, integer promotion, struct-return layout, and optional libffi complex-type support must all match exactly or reflective calls will misbehave in subtle ways.

## Test/Build Signals
Validation is mostly indirect: successful libgo/runtime build for supported targets plus runtime tests that exercise the exported symbol or startup path.
