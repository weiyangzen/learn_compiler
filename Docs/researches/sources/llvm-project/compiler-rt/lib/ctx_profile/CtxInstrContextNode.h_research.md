# Research: sources/llvm-project/compiler-rt/lib/ctx_profile/CtxInstrContextNode.h

## Purpose
Defines contextual instrumentation profile node layout, counters, callsite arrays, and arena metadata helpers.

## Important APIs/Data Structures
- functions: `ContextNode`, `getAllocSize`, `counters_size`, `callsites_size`, `guid`, `size`, `entrycount`.
- types/classes: `ContextNode`, `ProfileWriter`.
- macros: `LLVM_PROFILEDATA_CTXINSTRCONTEXTNODE_H`, `CTXPROF_FUNCTION_DATA`.

## Control Flow
Control flow is mostly straight-line helper logic, with preprocessor conditionals selecting target ABI, format, or availability paths.

## Dependencies
- includes `stdint.h`, `stdlib.h`.
- conditional compilation: `LLVM_PROFILEDATA_CTXINSTRCONTEXTNODE_H`.

## Integration Points
Integrated with LLVM contextual profile instrumentation, sanitizer_common allocation and synchronization helpers, and ctx_profile unit tests.

## Risks
- thread-local state, arena lifetime, recursive context trees, and profile serialization can race or corrupt data if invariants drift.

## Test/Build Signals
- source file size observed: 157 lines.
- validated by ctx_profile unit tests and instrumented-profile runtime integration tests.
