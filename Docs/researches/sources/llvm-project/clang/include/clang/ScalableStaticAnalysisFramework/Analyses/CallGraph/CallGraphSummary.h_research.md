# Research: sources/llvm-project/clang/include/clang/ScalableStaticAnalysisFramework/Analyses/CallGraph/CallGraphSummary.h

Source group: `group-004808-4349ccab312c`
Grouped report: `Docs/researches/groups/group-004808-4349ccab312c_research.md`

## `sources/llvm-project/clang/include/clang/ScalableStaticAnalysisFramework/Analyses/CallGraph/CallGraphSummary.h`
- Purpose: SSAF per-entity summary capturing direct/virtual call edges for one function definition.
- Important symbols: `CallGraphSummary`, nested `Location`, fields `Definition`, `DirectCallees`, `VirtualCallees`, `PrettyName`, static summary name `"CallGraph"`.
- Dependencies/integration/risk: derives from `EntitySummary` and uses `EntityId`; header documents known coverage gaps: no indirect calls, no `ObjCMessageExpr`, no primary template functions.
