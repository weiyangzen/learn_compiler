# Research: sources/llvm-project/llvm/lib/Analysis/RuntimeLibcallInfo.cpp

Source group: `group-006259-c119277c971c`
Grouped report: `Docs/researches/groups/group-006259-c119277c971c_research.md`

## `sources/llvm-project/llvm/lib/Analysis/RuntimeLibcallInfo.cpp`
- Purpose: exposes runtime library call information as a module analysis and legacy immutable pass.
- Important symbols/config: `RuntimeLibraryAnalysis` constructors and `run`; `RuntimeLibraryInfoWrapper`; `createRuntimeLibraryInfoWrapperPass`; `RTLIB::RuntimeLibcallsInfo::invalidate`.
- Dependencies: `RuntimeLibcallInfo.h`, pass initialization.
- Integration role: lazily materializes `RTLIB::RuntimeLibcallsInfo` either from explicit target/ABI parameters captured in the analysis object or from the `Module` when absent. Legacy wrapper is an immutable pass preserving all analyses.
- Risks/study notes: invalidation assumes effective statelessness unless explicitly not preserved. The wrapper has two storage members visible here (`RTLA` in default ctor, `RTLCI` in parameterized ctor), so understanding actual data flow requires the header; this source alone shows the analysis is mostly thin plumbing around `RuntimeLibcallsInfo`.
