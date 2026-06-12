# Research: sources/llvm-project/compiler-rt/lib/tsan/rtl/tsan_stack_trace.cpp

## Purpose
This file implements variable-size stack trace storage and TSan's buffered stack unwinding hook for native builds.

## Important APIs/data structures
The main type is `VarSizeStackTrace`, derived from sanitizer `StackTrace`, with `trace_buffer`. Methods include constructor, destructor, `ResizeBuffer`, `Init`, and `ReverseOrder`. It also defines `__sanitizer::BufferedStackTrace::UnwindImpl` for non-Go builds.

## Control flow
`Init` reallocates the backing buffer, copies PCs, and optionally appends an extra top PC. `ReverseOrder` swaps PCs in place. `UnwindImpl` obtains current thread stack bounds, chooses fast or slow unwind policy, and delegates to `BufferedStackTrace::Unwind`.

## Dependencies
It depends on `tsan_stack_trace.h`, `tsan_rtl.h`, `tsan_mman.h`, sanitizer stack trace APIs, and platform stack-bound discovery.

## Integration points
Race reporting uses `VarSizeStackTrace` for reconstructed current and historical stacks. Unit tests exercise both variable-size and buffered stack traces. `PrintCurrentStack` in `tsan_rtl_report.cpp` uses these stack abstractions before symbolization.

## Risks
`ResizeBuffer` frees and reallocates on every size change; callers must not retain stale `trace` pointers. `UnwindImpl` relies on accurate stack bounds for fast unwinding. Go builds bypass the native unwind implementation.

## Test/build signals
`tsan_stack_test.cpp` validates initialization, trimming behavior, and trace order. Native builds should compile the `UnwindImpl`; Go configurations should exclude it.
