# Research: sources/gcc/libgo/go/runtime/testdata/testwinlib/main.c

## Purpose
This Windows test program validates vectored exception and continue handler behavior when Go code and C callbacks interact with `DebugBreak`. It simulates a debugger attaching late, then checks that breakpoint exceptions are routed and resumed as expected.

## Important APIs/Data Structures
- Global counters: `exceptionCount`, `continueCount`
- Windows handlers:
  - `customExceptionHandlder(struct _EXCEPTION_POINTERS *ExceptionInfo)`
  - `customContinueHandlder(struct _EXCEPTION_POINTERS *ExceptionInfo)`
- Test callback: `throwFromC()` calls `DebugBreak()`
- `main()` orchestrates setup and verification
- External integration through `testwinlib.h`, including `Dummy()` and `CallMeBack(...)`

## Control Flow
`main` first calls `Dummy()` so Go/library initialization happens before handler registration. It then installs a vectored exception handler and a vectored continue handler. `CallMeBack(throwFromC)` triggers `DebugBreak` through the library. The exception handler intercepts `EXCEPTION_BREAKPOINT`, increments `exceptionCount`, edits the thread context to skip over the trap by rewriting `Rip` and `Rsp`, and resumes execution. The continue handler counts matching continue events. Finally the handlers are removed and the counts are printed.

## Dependencies
- `<windows.h>`, `<stdio.h>`
- `testwinlib.h` for the imported library-facing functions
- Windows x86_64 context fields `Rip` and `Rsp`

## Integration Points
- Integrates with a Go-built or Go-linked Windows library exposing `Dummy` and `CallMeBack`.
- The callback path lets the C main program trigger a breakpoint from inside library-mediated control flow.
- Handler registration order matters because the test wants to model a debugger attaching after some Go code has already run.

## Risks
- The handler rewrites `Rip`/`Rsp` directly, which is architecture-specific and fragile.
- The implementation assumes the return address is at `Rsp`; that is valid for the targeted calling convention but not portable.
- The misspelled handler names are harmless technically but make code search slightly less reliable.

## Test/Build Signals
- Diagnostic output and explicit handler setup/teardown show this is a standalone executable test harness.
- The comment about a "lazily" attached debugger makes the target scenario explicit: breakpoint handling after prior Go initialization.
