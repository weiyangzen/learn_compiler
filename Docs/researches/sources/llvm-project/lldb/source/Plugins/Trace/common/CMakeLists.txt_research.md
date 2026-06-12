# Research: sources/llvm-project/lldb/source/Plugins/Trace/common/CMakeLists.txt

## Purpose
Defines the shared LLDB trace support library used by concrete trace plugins. In this subset it builds the post-mortem trace thread implementation.

## Important APIs/data structures
- `add_lldb_library(lldbPluginTraceCommon ...)`: creates the common trace support target.
- Source list: `ThreadPostMortemTrace.cpp`.
- Link libraries: `lldbCore` and `lldbTarget`.

## Control flow
The file directly declares one LLDB library target with no conditionals. Consumers link against this common target when they need shared trace-thread behavior.

## Dependencies
Requires LLDB CMake macros and core/target libraries. The implementation depends on target-thread and register-context facilities supplied by those libraries.

## Integration points
`lldbPluginTraceIntelPT` links `lldbPluginTraceCommon`, and `ThreadDecoder.cpp` includes `ThreadPostMortemTrace.h` for trace session threads.

## Risks
As common trace code grows, missing link dependencies can surface only in plugins that use the target. The current target is small and has low configuration complexity.

## Test/build signals
Successful build of `lldbPluginTraceCommon` validates the common trace support path. Post-mortem trace loading tests provide functional coverage for the contained thread implementation.
