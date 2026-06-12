# Research: sources/gcc/libsanitizer/tsan/tsan_stack_trace.cpp

## Purpose
Implements a heap-backed stack-trace container for ThreadSanitizer and provides the standalone unwind hook used by `BufferedStackTrace` on non-Go targets.

## Important APIs/Data Structures
- Key APIs/symbols: `VarSizeStackTrace`, `ResizeBuffer`, `Init`, `ReverseOrder`, `UnwindImpl`.
- Build/feature gates: `SANITIZER_GO`.

## Control Flow
The `VarSizeStackTrace` methods resize an owned buffer, copy PCs into it, and optionally reverse the order so the runtime can present or replay stacks in the direction it needs. The trailing `UnwindImpl` shim plugs ThreadSanitizer stack-bound discovery into the shared sanitizer unwinder.

## Dependencies
Visible source dependencies: `"tsan_stack_trace.h"`, `"tsan_rtl.h"`, `"tsan_mman.h"`. Important compile/runtime gates: `SANITIZER_GO`.

## Integration Points
This is used by trace replay, current-stack capture, report reconstruction, and printing. It depends on `tsan_mman` for allocation and on `tsan_rtl` for stack-bound queries.

## Risks
The logic is small but central: incorrect ownership or size handling breaks report reconstruction, and the unwind hook must match the stack conventions expected by `sanitizer_common`. The implementation avoids fancy containers because it must be safe in low-level runtime contexts.

## Test/Build Signals
Signals are compile-time compatibility with `sanitizer_stacktrace.h` and runtime success in any report path that allocates or reverses variable-size traces. A mismatch usually surfaces as truncated or corrupted stacks.
