# Research: sources/llvm-project/compiler-rt/lib/ctx_profile/CtxInstrProfiling.h

## Purpose
Declares contextual instrumentation profiling ABI types, TLS slots, context roots, arenas, and runtime functions.

## Important APIs/Data Structures
- functions: `size`, `isScratch`, `canBeRoot`.
- types/classes: `ArenaTest_ZeroInit_Test`, `Arena`, `ContextRoot`, `FunctionData`.
- macros: `CTX_PROFILE_CTXINSTRPROFILING_H_`, `_PTRDECL`, `_VOLATILE_PTRDECL`, `_MUTEXDECL`, `_CONTEXT_PTR`.

## Control Flow
Control flow is mostly straight-line helper logic, with preprocessor conditionals selecting target ABI, format, or availability paths.

## Dependencies
- includes `CtxInstrContextNode.h`, `sanitizer_common/sanitizer_dense_map.h`, `sanitizer_common/sanitizer_mutex.h`, `sanitizer/common_interface_defs.h`.
- conditional compilation: `CTX_PROFILE_CTXINSTRPROFILING_H_`.
- depends on sanitizer_common/runtime support APIs.

## Integration Points
Integrated with LLVM contextual profile instrumentation, sanitizer_common allocation and synchronization helpers, and ctx_profile unit tests.

## Risks
- thread-local state, arena lifetime, recursive context trees, and profile serialization can race or corrupt data if invariants drift.

## Test/Build Signals
- source file size observed: 230 lines.
- validated by ctx_profile unit tests and instrumented-profile runtime integration tests.
