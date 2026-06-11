# Research: sources/llvm-project/clang/test/APINotes/Inputs/Headers/ExternCtx.h

Source group: `group-005010-3feb20662402`
Grouped report: `Docs/researches/groups/group-005010-3feb20662402_research.md`

## `sources/llvm-project/clang/test/APINotes/Inputs/Headers/ExternCtx.h`
- Purpose: fixture for declarations inside `extern "C"` and `extern "C++"` blocks.
- Important symbols: static globals/functions in both language-linkage contexts.
- Dependencies/integration: used by `extern-context.cpp` to verify APINotes can target these entities correctly.
- Risks/study notes: nested linkage specs affect naming and matching, so this is a useful edge-case input.
