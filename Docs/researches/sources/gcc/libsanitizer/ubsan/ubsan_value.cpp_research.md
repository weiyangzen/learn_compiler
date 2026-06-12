# Research: sources/gcc/libsanitizer/ubsan/ubsan_value.cpp

## Purpose
Decodes compiler-marshaled UBSan runtime values back into signed integers, unsigned integers, floating-point values, and optional Objective-C class names for diagnostics.

## Important APIs/Data Structures
- Key APIs/symbols: `getObjCClassName`, `getSIntValue`, `isInlineInt`, `getType`, `getUIntValue`, `getPositiveIntValue`, `getFloatValue`, `isInlineFloat`.
- Build/feature gates: `SANITIZER_APPLE`.

## Control Flow
The implementation examines the `TypeDescriptor`, decides whether a value is inline or indirect, and then sign-extends, zero-extends, or bitcasts accordingly. On Apple targets it can lazily discover the Objective-C runtime with `dlopen`/`dlsym` to name object classes without taking a static dependency.

## Dependencies
Visible source dependencies: `"ubsan_platform.h"`, `"ubsan_value.h"`, `"sanitizer_common/sanitizer_common.h"`, `"sanitizer_common/sanitizer_libc.h"`, `"sanitizer_common/sanitizer_mutex.h"`, `<dlfcn.h>`. Important compile/runtime gates: `CAN_SANITIZE_UB`, `SANITIZER_APPLE`.

## Integration Points
Every handler that prints actual operand values depends on this file, and the ObjC helper is used by Objective-C-specific diagnostics. It is tightly coupled to the encoding rules documented in `ubsan_value.h` and to compiler code generation.

## Risks
Any mismatch with the compiler’s value-passing convention produces misleading diagnostics rather than obvious crashes. The code also has architecture-sensitive branches for big-endian float extraction and optional `__int128` support, both of which are easy places for latent portability bugs.

## Test/Build Signals
Signals include cross-type handler tests, especially wide integers, floats, and Objective-C integrations on Apple platforms. The compile-time `HAVE_INT128_T` path split is another concrete build dimension.
