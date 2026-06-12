# Research: sources/gcc/libsanitizer/sanitizer_common/sanitizer_win_thunk_interception.cpp

## Purpose
Implements the application-side thunk initialization needed for Windows sanitizer DLL interception and weak-function registration.

## Important APIs/Data Structures
- `override_function(...)`, `register_weak(...)`: small wrappers around imported sanitizer DLL exports.
- `initialize_thunks(...)`: iterates arrays of thunk function pointers.
- Section markers in `.INTR$*`, `.WEAK$*`, `.CRT$XIB`, `.CRT$XLAB`.
- `__sanitizer_thunk_init()`: one-time startup initializer.

## Control Flow
At load time, `__sanitizer_thunk_init` runs once, walks the `.INTR` section to patch intercepted functions, then walks the `.WEAK` section to register weak overrides. The file arranges early execution through CRT section placement and also installs a DLL attach callback that invokes the same initializer on process attach.

## Dependencies
Depends on thunk declarations, imported sanitizer interception exports, section/linker features, and `sanitizer_common_interface.inc` macros that expand to weak registrations.

## Integration Points
This file lives in application or thunk modules that cannot rely on a normal import library alone. Other sanitizer components populate the `.INTR` and `.WEAK` sections using macros from the companion header.

## Risks
Correctness depends on CRT section ordering and one-time initialization before user constructors call intercepted functions. If the thunk runs too late, early libc calls may bypass sanitizer interception and create startup false negatives.

## Test/Build Signals
Only built for static or dynamic runtime thunk configurations. The strongest signal is successful early interception in Windows DLL/static-runtime configurations, especially before ordinary C/C++ initializers run.
