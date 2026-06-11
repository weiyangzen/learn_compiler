# Research: sources/llvm-project/clang/include/clang/Analysis/Analyses/UnsafeBufferUsage.h

Source group: `group-004778-9df78a290a8f`
Grouped report: `Docs/researches/groups/group-004778-9df78a290a8f_research.md`

## `sources/llvm-project/clang/include/clang/Analysis/Analyses/UnsafeBufferUsage.h`
- Purpose: API for analyzing raw-pointer buffer usage and proposing safer C++ replacements.
- Important symbols: `VariableGroupsManager` defines “fix together” variable groups; `FixitStrategy` maps variables to target replacement kinds (`Span`, `Iterator`, `Array`, `Vector`, or `Wontfix`); `UnsafeBufferUsageHandler` is the main callback surface for unsafe operations, libc calls, grouped fixes, and suppression decisions; `checkUnsafeBufferUsage(...)` runs the analysis; `internal::anyConflict` and `matchUnsafePointers` expose helper/test hooks.
- Dependencies/integration: depends on AST declarations/statements/typed nodes plus `FixItHint`; suppression and attribute-text queries are delegated back to the consumer.
- Risks/study notes: grouped fixits imply cross-variable consistency constraints; debug-note plumbing exists only under `#ifndef NDEBUG`; callers that emit suggestions should use conflict checking because fixits are intentionally large and composite.
