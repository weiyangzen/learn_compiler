# Research: sources/llvm-project/clang/test/AST/ast-print-openacc-cache-construct.cpp

Source group: `group-005031-4251dbe5ccfd`
Grouped report: `Docs/researches/groups/group-005031-4251dbe5ccfd_research.md`

## `sources/llvm-project/clang/test/AST/ast-print-openacc-cache-construct.cpp`
Purpose: validates printing of OpenACC `cache` directives, including `readonly:` modifiers and array-section syntax. Important symbols are loop-local `Array` and the two `#pragma acc cache(...)` forms inside `foo()`. Integration role: narrow printer regression for OpenACC directive syntax normalization.
