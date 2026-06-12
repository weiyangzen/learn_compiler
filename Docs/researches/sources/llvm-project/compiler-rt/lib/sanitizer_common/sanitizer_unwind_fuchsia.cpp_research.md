# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/sanitizer_unwind_fuchsia.cpp

## Purpose
`sanitizer_unwind_fuchsia.cpp` implements Fuchsia-specific slow unwinding for sanitizer stack traces.

## Important APIs/Data Structures
Under `SANITIZER_CAN_SLOW_UNWIND`, it defines `Unwind_Trace()`, `BufferedStackTrace::UnwindSlow(uptr pc, u32 max_depth)`, and the signal-context overload.

## Control Flow
The slow path collects PCs with `_Unwind_Backtrace()`, stops on low page addresses or max depth, verifies at least one frame, pops the current wrapper frame or located target frame, and installs the supplied PC as frame zero. The signal-context overload is deliberately unreachable because Fuchsia does not provide that context model here.

## Dependencies
The file is gated by `SANITIZER_FUCHSIA` and uses `<unwind.h>`, `limits.h`, sanitizer common helpers, page-size helpers, and `BufferedStackTrace`.

## Integration Points
It supplies the platform implementation for sanitizer report stack capture on Fuchsia.

## Risks
Signal-context unwinding is unsupported and will abort if called. The low-page stop heuristic must match Fuchsia address-space expectations. Frame correction assumes the unwinder reports a usable current frame.

## Test/Build Signals
Build signals are Fuchsia target compilation when slow unwind is enabled. Runtime signals are stable stack reports, correct top-frame replacement, and no accidental calls to the signal-context overload.
