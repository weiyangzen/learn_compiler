# Research: sources/gcc/libsanitizer/tsan/tsan_symbolize.cpp

## Purpose
Provides ThreadSanitizer-specific symbolization entry points for code PCs and data addresses, including support for external/JIT-managed PCs.

## Important APIs/Data Structures
- Key types: `SymbolizedStackBuilder`.
- Key APIs/symbols: `EnterSymbolizer`, `ExitSymbolizer`, `__tsan_symbolize_external`, `__tsan_symbolize_external_ex`, `AddFrame`, `SymbolizeCode`, `SymbolizeData`, `SymbolizeFlush`.
- Build/feature gates: `SANITIZER_WEAK_DEFAULT_IMPL`.

## Control Flow
The runtime enters a symbolizer-protected mode with `EnterSymbolizer`, uses either an external callback path or the shared `Symbolizer` API to materialize frames, and later flushes symbolizer state when needed. The external-PC path supports both a legacy single-frame callback and a newer multi-frame builder API.

## Dependencies
Visible source dependencies: `"tsan_symbolize.h"`, `"sanitizer_common/sanitizer_common.h"`, `"sanitizer_common/sanitizer_placement_new.h"`, `"sanitizer_common/sanitizer_symbolizer.h"`, `"tsan_flags.h"`, `"tsan_report.h"`, `"tsan_rtl.h"`. Important compile/runtime gates: `SANITIZER_WEAK_DEFAULT_IMPL`.

## Integration Points
This file is called by report construction and any stack-printing path. It depends on `cur_thread()` state, `sanitizer_symbolizer`, and the weak external symbolization hooks that embedders can override.

## Risks
Symbolization must not reenter instrumented interceptors, so the thread-local ignore toggles are essential. The dual legacy/new external APIs also create compatibility pressure: removing either prematurely would break JIT or managed-runtime integrations.

## Test/Build Signals
Compile-time success depends on `sanitizer_symbolizer` and `tsan_report` types aligning. Runtime signals are readable stacks for both native and external PCs, and lack of deadlocks while symbolizing reports.
