# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/sanitizer_unwind_aix.cpp

## Purpose
`sanitizer_unwind_aix.cpp` implements slow stack unwinding for AIX sanitizer runtimes using the platform `_Unwind_Backtrace` API.

## Important APIs/Data Structures
The file defines `BufferedStackTrace::UnwindSlow(uptr pc, u32 max_depth)` and the context overload, plus internal `UnwindTraceArg` and `Unwind_Trace()` callback logic.

## Control Flow
`UnwindSlow()` clears the stack, runs `_Unwind_Backtrace()`, stops when max depth is reached or a kernel-range PC is seen, pops frames until the requested PC is at the top, and overwrites frame zero with the supplied PC. The context overload requires a non-null context but delegates to the normal slow unwinder.

## Dependencies
It is gated by `SANITIZER_AIX` and depends on `<unwind.h>`, `sanitizer_common.h`, and `sanitizer_stacktrace.h`.

## Integration Points
This is the AIX implementation behind the shared `BufferedStackTrace` slow unwind interface consumed by sanitizer reports and diagnostics.

## Risks
Kernel-address filtering uses AIX-specific address ranges. The context overload does not use signal-context registers, so signal unwinds may be less precise. Correct frame popping depends on `_Unwind_Backtrace` behavior outside sanitizer control.

## Test/Build Signals
Build signals are AIX-only compilation and linkage against an unwinder. Runtime signals include non-empty traces, no kernel frames above the stop boundary, and reported traces whose first frame equals the supplied PC.
