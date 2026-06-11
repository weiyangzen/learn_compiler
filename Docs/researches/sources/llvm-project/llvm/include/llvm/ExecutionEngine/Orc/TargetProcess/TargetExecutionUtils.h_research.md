# Research: sources/llvm-project/llvm/include/llvm/ExecutionEngine/Orc/TargetProcess/TargetExecutionUtils.h

Source group: `group-006193-18a95d7e13c3`
Grouped report: `Docs/researches/groups/group-006193-18a95d7e13c3_research.md`

## `sources/llvm-project/llvm/include/llvm/ExecutionEngine/Orc/TargetProcess/TargetExecutionUtils.h`
Purpose: declares helpers to run JIT-produced entrypoints as `main`, `void()`, or `int(int)` functions. Important symbols/config: `runAsMain`, `runAsVoidFunction`, `runAsIntFunction`, and optional `ProgramName`. Dependencies/integration: these are called by EPC implementations after converting executor addresses to in-process function pointers. Risks/study notes: `runAsMain`’s argument construction rules are documented here; many real `main` functions expect at least argv[0], so empty program-name/arg combinations are potentially surprising.
