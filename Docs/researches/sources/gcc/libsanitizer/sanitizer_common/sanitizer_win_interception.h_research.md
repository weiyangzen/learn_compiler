# Research: sources/gcc/libsanitizer/sanitizer_common/sanitizer_win_interception.h

## Purpose
Declares the Windows-side callback registration hook used by sanitizer weak-function interception infrastructure.

## Important APIs/Data Structures
- `using RegisterWeakFunctionCallback = void (*)();`
- `void AddRegisterWeakFunctionCallback(uptr export_address, RegisterWeakFunctionCallback cb);`

## Control Flow
The header exposes a single registration point; consumers associate a callback with a sanitizer export address so it can be triggered when `__sanitizer_register_weak_function` installs a user implementation.

## Dependencies
Depends on Windows platform gating plus sanitizer common and internal type definitions.

## Integration Points
Included by Windows runtime components that need to defer setup until a weak function has been replaced by user code.

## Risks
Low by itself; the real behavioral constraints are in the implementation, especially the expectation that registration and callback execution happen during early loader-controlled initialization.

## Test/Build Signals
Build correctness is mainly API/ABI consistency with the companion `.cpp`. Functional signal comes from weak-registration scenarios in Windows sanitizer startup tests.
