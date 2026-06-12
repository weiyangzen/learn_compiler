# Research: sources/llvm-project/compiler-rt/lib/ctx_profile/RootAutoDetector.cpp

## Purpose
Implements automatic root detection for contextual profiling by observing instrumented callsite and callee state.

## Important APIs/Data Structures
- functions: `BufferedStackTrace::UnwindImpl`, `RootAutoDetector::start`, `RootAutoDetector::join`, `RootAutoDetector::sample`, `RootAutoDetector::collectStack`, `PerThreadCallsiteTrie::getFctStartAddr`, `PerThreadCallsiteTrie::insertStack`, `PerThreadCallsiteTrie::determineRoots`.

## Control Flow
The detector records candidate root entries and observed calls, filters nested contextual execution, and exposes root decisions used by the profiling runtime.

## Dependencies
- includes `RootAutoDetector.h`, `CtxInstrProfiling.h`, `sanitizer_common/sanitizer_common.h`, `sanitizer_common/sanitizer_placement_new.h`, `assert.h`, `dlfcn.h`, `pthread.h`.
- depends on sanitizer_common/runtime support APIs.

## Integration Points
Integrated with LLVM contextual profile instrumentation, sanitizer_common allocation and synchronization helpers, and ctx_profile unit tests.

## Risks
- thread-local state, arena lifetime, recursive context trees, and profile serialization can race or corrupt data if invariants drift.

## Test/Build Signals
- source file size observed: 193 lines.
- validated by ctx_profile unit tests and instrumented-profile runtime integration tests.
