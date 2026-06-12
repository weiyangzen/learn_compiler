# Research: sources/gcc/libgo/go/reflect/makefunc_ffi_c.c

## Purpose
This file implements the gccgo/libffi support behind `reflect.MakeFunc`. It either prepares libffi closures that dispatch into Go or panics at runtime when libgo is built without the needed FFI closure support.

## Important APIs/Data Structures
The exported entry point is `makeFuncFFI(void *cif, void *impl)`, mapped to `reflect.makeFuncFFI`. Under `USE_LIBFFI_CLOSURES`, the core callback path uses `ffi_cif`, `ffi_go_closure`, `Location`, and `Slice`, along with Go callbacks `ffiCallbackGo`, `makefuncfficanrecover`, and `makefuncreturning`.

## Control Flow
When closures are supported, `makeFuncFFI` calls `ffi_prep_go_closure` with the internal `ffi_callback`. `ffi_callback` captures callers with `runtime_callers`, skips internal `ffi_` frames, notifies Go recovery bookkeeping when appropriate, invokes `ffiCallbackGo` to marshal args/results, and then marks function return if recovery metadata was installed. Without closure support, `makeFuncFFI` immediately panics via `runtime_panicstring`.

## Dependencies
The file depends on `runtime.h`, optional `ffi.h`, libffi configuration macros, and gccgo runtime helpers. It also depends on ABI details such as `ffi_arg` word size and host endianness when forwarding callback information into Go.

## Integration Points
This is a critical bridge between Go reflection and libffi. `reflect.MakeFunc` uses it to manufacture callable function values whose invocation enters C closure machinery and then re-enters Go with marshaled arguments and result storage.

## Risks
This path is sensitive to stack shape, calling conventions, endianness, and panic-recovery semantics, so subtle ABI mistakes can cause crashes or broken `recover` behavior. The fallback panic path is also important: builds without FFI must fail clearly rather than producing malformed function values.

## Test/Build Signals
The compile-time split on `USE_LIBFFI` and `FFI_GO_CLOSURES` is the main build signal. The detailed comments around stack walking and recovery show prior attention to correctness at the Go/C boundary, indicating this file supports behavior that ordinary unit tests need to exercise carefully.
