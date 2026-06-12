# Research: sources/llvm-project/compiler-rt/lib/interception/interception_win.h

## Purpose

`interception_win.h` declares Windows-specific interception APIs and maps generic sanitizer interception macros to Windows patching functions.

## Important APIs and Data Structures

The header declares address-based and name-based `OverrideFunction`, `InternalGetProcAddress`, `OverrideImportedFunction`, `SetErrorReportCallback`, patching strategy functions exposed for tests, `TestOnlyReleaseTrampolineRegions`, and `TestOnlyGetInstructionSize`. It defines `INTERCEPT_FUNCTION_WIN`, `INTERCEPT_FUNCTION_VER_WIN`, and `INTERCEPT_FUNCTION_DLLIMPORT`.

## Control Flow

When `INTERCEPTION_DYNAMIC_CRT` is set, `INTERCEPT_FUNCTION_WIN` patches by exported name. Otherwise it patches the direct function address. `INTERCEPT_FUNCTION_DLLIMPORT` patches a specific import in a specific user DLL.

## Dependencies

It depends on `SANITIZER_WINDOWS`, `INCLUDED_FROM_INTERCEPTION_LIB`, `uptr`, `SIZE_T`, `REAL`, and `WRAP` from `interception.h`.

## Integration Points

`interception.h` includes this header for Windows targets. Sanitizer runtimes use its macros through the generic `INTERCEPT_FUNCTION` interface, while unit tests call the strategy-specific APIs directly.

## Risks

Macro selection changes interception semantics between static and dynamic CRT builds. Exposed test-only APIs must remain in sync with implementation behavior. DLL import patching requires exact module and function names.

## Test/Build Signals

Signals include successful Windows compilation, correct macro expansion for CRT mode, passing interception unit tests, and meaningful error callbacks from unsupported patching cases.
