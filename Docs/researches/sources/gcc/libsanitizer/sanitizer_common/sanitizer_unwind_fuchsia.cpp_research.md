# Research: sources/gcc/libsanitizer/sanitizer_common/sanitizer_unwind_fuchsia.cpp

## Purpose
Implements the slow stack unwinder for Fuchsia targets using `_Unwind_Backtrace`.

## Important APIs/Data Structures
- `struct UnwindTraceArg { BufferedStackTrace *stack; u32 max_depth; }`
- `_Unwind_Reason_Code Unwind_Trace(...)`: callback that collects PCs.
- `BufferedStackTrace::UnwindSlow(uptr pc, u32 max_depth)`
- `BufferedStackTrace::UnwindSlow(uptr pc, void *context, u32 max_depth)`

## Control Flow
When `SANITIZER_CAN_SLOW_UNWIND` is enabled, `UnwindSlow` clears the trace, invokes `_Unwind_Backtrace`, stores PCs above the first page, and then post-processes the trace so the supplied `pc` becomes the top frame. The signal-context overload is explicitly unsupported on Fuchsia and aborts with `UNREACHABLE`.

## Dependencies
Depends on Fuchsia platform gating, `<unwind.h>`, sanitizer common helpers, and `BufferedStackTrace` utilities such as `LocatePcInTrace` and `PopStackFrames`.

## Integration Points
Used by sanitizer reporting paths that need a portable but slower unwind fallback on Fuchsia.

## Risks
The file does not support context-based unwinding, so signal-handler stack recovery must come from other mechanisms. The invalid-PC cutoff assumes low addresses are never meaningful code pointers.

## Test/Build Signals
Only built under `SANITIZER_FUCHSIA`, with the slow-unwind logic further gated by `SANITIZER_CAN_SLOW_UNWIND`. Stack-trace tests on Fuchsia and assertions on depth handling are the primary signals.
