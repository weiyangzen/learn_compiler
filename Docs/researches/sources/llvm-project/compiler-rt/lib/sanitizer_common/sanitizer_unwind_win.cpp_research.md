# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/sanitizer_unwind_win.cpp

## Purpose
`sanitizer_unwind_win.cpp` implements Windows-specific slow stack unwinding for sanitizer reports.

## Important APIs/Data Structures
It defines `BufferedStackTrace::UnwindSlow()` overloads, `FallbackFunctionTableAccess()`, and `FallbackGetModuleBase()`. The context overload configures `STACKFRAME64` from `CONTEXT` registers for x86, x64, ARM, ARM64, and MIPS32 Windows cases.

## Control Flow
Without a context, it calls `CaptureStackBackTrace()`, drops frames up to the supplied PC, and replaces the first frame. With a context, it initializes DbgHelp, selects the machine type, fills PC/frame/stack register offsets, and iterates `StackWalk64()` until max depth.

## Dependencies
The file is gated by `SANITIZER_WINDOWS`, excludes Go runtime handling, and depends on Windows headers, DbgHelp wrappers, stacktrace storage, and symbolizer initialization.

## Integration Points
It backs sanitizer stack traces on Windows, including exception/signal-report paths where a `CONTEXT` is available.

## Risks
DbgHelp function-table lookup can miss dynamic code unless the Rtl fallback works. Register selection must stay aligned with Windows architecture ABIs. `CaptureStackBackTrace()` may be slow and can report wrapper frames that require correction.

## Test/Build Signals
Build signals include Windows target linkage with DbgHelp wrappers. Runtime signals are meaningful exception stack traces, correct unwinding of dynamically registered function tables on x64, and the supplied PC appearing as the first frame.
