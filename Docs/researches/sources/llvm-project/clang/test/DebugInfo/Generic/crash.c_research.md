# Research: sources/llvm-project/clang/test/DebugInfo/Generic/crash.c

Source group: `group-005802-9949ec4eac10`
Grouped report: `Docs/researches/groups/group-005802-9949ec4eac10_research.md`

## `sources/llvm-project/clang/test/DebugInfo/Generic/crash.c`
Purpose: pure crash-regression test for complex block/nested-call parsing plus a later empty-line-marker section. Important symbols are `LEGACY_dispatch_call`, nested blocks around `dispatch_async`, and the trailing `# 1 ""` / `PS p2` fragment. Integration role is frontend robustness rather than semantic checking; risk is mostly parser/codegen crash recurrence.
