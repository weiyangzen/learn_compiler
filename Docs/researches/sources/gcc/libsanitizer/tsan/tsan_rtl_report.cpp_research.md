# Research: sources/gcc/libsanitizer/tsan/tsan_rtl_report.cpp

## Purpose
Builds high-level ThreadSanitizer reports from low-level race, thread, mutex, sleep, and location evidence. It is the last runtime layer between raw trace/shadow state and the user-visible report printer and suppression hooks.

## Important APIs/Data Structures
- Key APIs/symbols: `OnReport`, `__tsan_on_report`, `StackStripMain`, `SymbolizeStackId`, `SymbolizeStack`, `ShouldReport`, `ScopedReportBase`, `AddStack`, `AddMemoryAccess`, `SymbolizeStackElems`, `AddUniqueTid`, `AddThread`, and 25 more.
- Build/feature gates: `TSAN_EXTERNAL_HOOKS`, `SANITIZER_WEAK_CXX_DEFAULT_IMPL`, `SANITIZER_WEAK_DEFAULT_IMPL`, `SANITIZER_GO`, `SANITIZER_DEBUG`, `SANITIZER_APPLE`, `SANITIZER_INTERFACE_ATTRIBUTE`.

## Control Flow
The file first symbolizes stacks, threads, mutexes, and data locations, then `OutputReport` checks suppressions, consults weak report hooks, prints the report, and updates report counters. The race path uses `RestoreStack` and `TraceReplay` to reconstruct the conflicting access history from per-thread trace parts before packaging it into `ScopedReport` objects.

## Dependencies
Visible source dependencies: `"sanitizer_common/sanitizer_common.h"`, `"sanitizer_common/sanitizer_internal_defs.h"`, `"sanitizer_common/sanitizer_libc.h"`, `"sanitizer_common/sanitizer_placement_new.h"`, `"sanitizer_common/sanitizer_stackdepot.h"`, `"sanitizer_common/sanitizer_stacktrace.h"`, `"tsan_defs.h"`, `"tsan_fd.h"`, `"tsan_flags.h"`, `"tsan_mman.h"`, `"tsan_platform.h"`, `"tsan_report.h"`, and 4 more. Important compile/runtime gates: `TSAN_EXTERNAL_HOOKS`, `SANITIZER_WEAK_CXX_DEFAULT_IMPL`, `SANITIZER_WEAK_DEFAULT_IMPL`, `SANITIZER_GO`, `SANITIZER_DEBUG`, `SANITIZER_APPLE`, `SANITIZER_INTERFACE_ATTRIBUTE`.

## Integration Points
It sits between `tsan_rtl.cpp`/access instrumentation, `tsan_trace.h` event storage, `tsan_symbolize.cpp`, `tsan_suppressions.cpp`, and `tsan_report.cpp`. Weak hooks such as `OnReport` and `__tsan_on_report` give tests and embeddings a way to intercept or observe reports without patching the runtime core.

## Risks
The main risk is incorrect reconstruction or premature suppression: if stack restoration misses a trace edge, reports may attribute the race to the wrong site or suppress a real bug as duplicate/spurious. The symbolization path also has to avoid reentering interceptors and deadlocking while locks are held, which is why the file is careful about lock ordering and Apple-specific unlock scopes.

## Test/Build Signals
No standalone tests live here, but the file exposes strong runtime signals: successful builds require `tsan_report`, `tsan_symbolize`, and `sanitizer_common` APIs to agree on stack/location formats, and runtime failures usually show up as malformed reports, duplicate suppression behavior, or inability to symbolize stacks.
