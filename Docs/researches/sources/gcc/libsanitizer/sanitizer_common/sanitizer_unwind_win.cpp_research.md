# Research: sources/gcc/libsanitizer/sanitizer_common/sanitizer_unwind_win.cpp

## Purpose
Implements Windows-specific slow stack unwinding for sanitizer stack traces.

## Important APIs/Data Structures
- `BufferedStackTrace::UnwindSlow(uptr pc, u32 max_depth)`: uses `CaptureStackBackTrace`.
- `BufferedStackTrace::UnwindSlow(uptr pc, void *context, u32 max_depth)`: uses `StackWalk64`.
- `STACKFRAME64`, `CONTEXT`, and machine-type selection for x86/x64/ARM/ARM64/MIPS.

## Control Flow
The no-context path captures the current thread stack with `CaptureStackBackTrace`, trims internal RTL frames by locating the target `pc`, and overwrites the top entry with the supplied `pc`. The context-based path copies the incoming `CONTEXT`, initializes DbgHelp, configures `STACKFRAME64` registers based on the active architecture, and iteratively calls `StackWalk64` until depth or walk failure.

## Dependencies
Depends on `windows.h`, sanitizer DbgHelp wrappers, stacktrace support, and symbolizer initialization (`InitializeDbgHelpIfNeeded`).

## Integration Points
Used by sanitizer reporting on Windows for ordinary traces and exception/signal-context-driven unwinds.

## Risks
Stack walking depends on correct machine-type and register initialization per architecture. DbgHelp behavior varies across environments, and comments in the file already note performance and correctness tradeoffs relative to other unwinding APIs.

## Test/Build Signals
Built only under `SANITIZER_WINDOWS`, excluding `SANITIZER_GO` for the implementation. Validation comes from Windows stack trace tests and any exception-reporting paths that rely on `StackWalk64`.
