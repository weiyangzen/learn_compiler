# Research: sources/llvm-project/clang/lib/Basic/Targets/XCore.cpp

Source group: `group-004855-ade32cdd4105`
Grouped report: `Docs/researches/groups/group-004855-ade32cdd4105_research.md`

## `sources/llvm-project/clang/lib/Basic/Targets/XCore.cpp`
- Purpose: Implements XCore preprocessor defines and builtin-table exposure.
- Important symbols/configuration: `getTargetDefines()` emits `__xcore__` and `__XS1B__`; builtins are generated from `BuiltinsXCore.def`.
- Dependencies/integration: Small adapter between `XCoreTargetInfo` and Clang macro/builtin infrastructure.
- Risks/study notes: No feature parsing or asm support lives here; target behavior is mostly fixed by the declaration-side defaults in `XCore.h`.
