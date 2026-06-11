# Research: sources/llvm-project/llvm/include/llvm/ExecutionEngine/Orc/Debugging/DebugInfoSupport.h

Source group: `group-006191-62c55a52dfc3`
Grouped report: `Docs/researches/groups/group-006191-62c55a52dfc3_research.md`

## `sources/llvm-project/llvm/include/llvm/ExecutionEngine/Orc/Debugging/DebugInfoSupport.h`
Declares helpers for preserving debug sections in a `jitlink::LinkGraph` and synthesizing a `DWARFContext` backed by copied memory buffers, plus a thin `DebugInfoPreservationPlugin` that injects preservation as a pre-prune pass. Dependencies are ORC core/object-linking, DWARFContext, and JITLink graph APIs; integration role is retaining enough debug-info section content for later debugger/profiler support. Risks are mainly memory-lifetime and plugin ordering related: callers must retain the returned backing `StringMap<unique_ptr<MemoryBuffer>>`, and pruning/transform passes must not run before preservation if debug data is needed.
