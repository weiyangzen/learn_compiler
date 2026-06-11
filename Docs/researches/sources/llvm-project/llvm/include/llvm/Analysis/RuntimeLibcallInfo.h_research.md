# Research: sources/llvm-project/llvm/include/llvm/Analysis/RuntimeLibcallInfo.h

Source group: `group-006161-6a56e32f1155`
Grouped report: `Docs/researches/groups/group-006161-6a56e32f1155_research.md`

## `sources/llvm-project/llvm/include/llvm/Analysis/RuntimeLibcallInfo.h`
- Purpose: provides analysis/pass wrappers around `RTLIB::RuntimeLibcallsInfo`, which describes target/runtime library call conventions.
- Important symbols/configuration: `RuntimeLibraryAnalysis` is the new-PM analysis, optionally seeded with baseline info or explicit target ABI parameters; it caches `LibcallsInfo` in an `optional`; `RuntimeLibraryInfoWrapper` is the legacy immutable-pass wrapper with lazy `getRTLCI(const Module&)`; `createRuntimeLibraryInfoWrapperPass()` constructs the legacy pass.
- Dependencies: uses `RuntimeLibcalls.h`, pass infrastructure, `Triple`, exception-handling and ABI enums, `ModuleAnalysisManager`.
- Integration role: centralizes runtime-libcall target configuration so codegen/analysis passes can query the right helper names and calling conventions without re-deriving them.
- Risks/study notes: lazy caching in the wrapper means first query triggers analysis with a dummy `ModuleAnalysisManager`; callers should note the wrapper is immutable-pass style, while the new analysis returns by value.
