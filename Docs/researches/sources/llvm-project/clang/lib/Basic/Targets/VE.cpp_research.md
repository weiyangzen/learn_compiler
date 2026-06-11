# Research: sources/llvm-project/clang/lib/Basic/Targets/VE.cpp

Source group: `group-004855-ade32cdd4105`
Grouped report: `Docs/researches/groups/group-004855-ade32cdd4105_research.md`

## `sources/llvm-project/clang/lib/Basic/Targets/VE.cpp`
- Purpose: Implements VE target predefined macros and builtin registration.
- Important symbols/configuration: Builtin tables are generated from `BuiltinsVE.def`; `getTargetDefines` emits `__ve`, `__ve__`, `__NEC__`, and GCC CAS capability macros.
- Dependencies/integration: Connects `VETargetInfo` to Clang builtin infrastructure via `Builtin::MakeInfos` and `TargetBuiltins`.
- Risks/study notes: Several FIXME comments note missing macro emission for fast-math/optimization/vectorization state; builtin coverage is table-driven, so the `.def` file is the next place to inspect.
