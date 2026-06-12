# Research: sources/gcc/libsanitizer/interception/interception_win.h

## Purpose
This header declares the Windows-specific interception backend and wraps it in macros that match the generic interception framework.

## Important APIs/data structures
- Public backend APIs in `__interception`: `OverrideFunction` by address or name, `InternalGetProcAddress`, `OverrideImportedFunction`, `SetErrorReportCallback`, and several `TestOnly*` helpers.
- `INTERCEPT_FUNCTION_WIN(func)` dispatches either by function name or direct address depending on `INTERCEPTION_DYNAMIC_CRT`.
- `INTERCEPT_FUNCTION_VER_WIN` aliases to the normal Windows interception macro because symbol versioning is not used here.
- `INTERCEPT_FUNCTION_DLLIMPORT` targets a single imported function inside a single user DLL.

## Control flow
This header contributes macro-level control flow only. Runtime activity begins when sanitizer initialization calls one of the `INTERCEPT_FUNCTION_*` macros, which forward into the backend implementation in `interception_win.cpp`.

## Dependencies
It depends on `interception.h` for the `REAL`, `WRAP`, and type machinery, plus `SANITIZER_WINDOWS` platform gating. The dynamic-CRT branch also depends on exported-name lookup rather than address-only patching.

## Integration points
It is the Windows-specific bridge between generic interceptors and the code-patching backend. The DLL-import macro is a notable integration point for selectively redirecting calls from a specific CRT or consumer DLL.

## Risks
The header exposes multiple interception modes because Windows deployments vary between dynamic CRT, static linkage, and import-table-based redirection. Using the wrong macro path can mean hooks silently miss their intended call sites.

## Test/build signals
The presence of `TestOnly*` declarations signals that `interception_win.cpp` is designed for targeted verification. Build-wise, this header keeps the Windows backend isolated behind a platform guard and inclusion contract.
