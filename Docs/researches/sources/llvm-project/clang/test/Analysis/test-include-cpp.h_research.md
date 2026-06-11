# Research: sources/llvm-project/clang/test/Analysis/test-include-cpp.h

Source group: `group-005048-01612712b5eb`
Grouped report: `Docs/researches/groups/group-005048-01612712b5eb_research.md`

## `sources/llvm-project/clang/test/Analysis/test-include-cpp.h`
Purpose: minimal header declaring `TestIncludeClass` with one instance method and one static method used by the companion `.cpp` test. Integration role: provides the included declaration context needed to exercise out-of-line method analysis. No analyzer-specific logic exists here; it is purely structural scaffolding.
