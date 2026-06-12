# Research: sources/llvm-project/compiler-rt/lib/ctx_profile/RootAutoDetector.h

## Purpose
Declares the root auto-detection helper used by contextual profiling instrumentation.

## Important APIs/Data Structures
- functions: `Trie`, `RootAutoDetector`.
- types/classes: `PerThreadCallsiteTrie`, `Trie`, `RootAutoDetector`, `PerThreadSamples`.
- macros: `CTX_PROFILE_ROOTAUTODETECTOR_H_`.

## Control Flow
Control flow is mostly straight-line helper logic, with preprocessor conditionals selecting target ABI, format, or availability paths.

## Dependencies
- includes `sanitizer_common/sanitizer_dense_map.h`, `sanitizer_common/sanitizer_internal_defs.h`, `sanitizer_common/sanitizer_stacktrace.h`, `sanitizer_common/sanitizer_vector.h`, `pthread.h`, `sanitizer/common_interface_defs.h`.
- conditional compilation: `CTX_PROFILE_ROOTAUTODETECTOR_H_`.
- depends on sanitizer_common/runtime support APIs.

## Integration Points
Integrated with LLVM contextual profile instrumentation, sanitizer_common allocation and synchronization helpers, and ctx_profile unit tests.

## Risks
- thread-local state, arena lifetime, recursive context trees, and profile serialization can race or corrupt data if invariants drift.

## Test/Build Signals
- source file size observed: 100 lines.
- validated by ctx_profile unit tests and instrumented-profile runtime integration tests.
