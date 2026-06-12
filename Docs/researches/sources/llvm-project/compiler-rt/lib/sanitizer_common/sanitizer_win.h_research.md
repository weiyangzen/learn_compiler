# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/sanitizer_win.h

## Purpose
`sanitizer_win.h` declares the small shared Windows-specific interface needed by sanitizer_common clients.

## Important APIs/Data Structures
It declares `bool IsHandledDeadlyException(DWORD exceptionCode)` in namespace `__sanitizer`.

## Control Flow
Callers pass a Windows exception code to decide whether sanitizer's deadly-exception machinery should handle it according to runtime flags.

## Dependencies
The header is gated by `SANITIZER_WINDOWS` and includes `sanitizer_platform.h` and `sanitizer_internal_defs.h`, which provide Windows basic types such as `DWORD` in this build context.

## Integration Points
It is included by Windows runtime code that needs exception filtering without depending on the full implementation file.

## Risks
The API is intentionally narrow, so adding more Windows declarations here should preserve platform gating. Behavior depends on flag parsing in the implementation rather than the header itself.

## Test/Build Signals
Compile-time inclusion on Windows and callers correctly linking against `sanitizer_win.cpp` are the main signals. Runtime signal is exception filtering matching user-configured handling flags.
