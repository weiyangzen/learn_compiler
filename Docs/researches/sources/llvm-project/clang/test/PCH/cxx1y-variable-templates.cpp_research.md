# Research: sources/llvm-project/clang/test/PCH/cxx1y-variable-templates.cpp

Source group: `group-006018-3f292ff1ab60`
Grouped report: `Docs/researches/groups/group-006018-3f292ff1ab60_research.md`

## `sources/llvm-project/clang/test/PCH/cxx1y-variable-templates.cpp`
Purpose: large chained-PCH regression for variable templates, explicit specializations, extern templates, type-mismatched redeclarations, and partial specializations. Important symbols span `var0a/var0b`, namespaces `join`, `spec`, `spec_join1`, and their explicit/partial specializations across three phases. Dependencies/integration: variable template ASTs, specialization merging, constexpr values, and chained update records. Risk/study note: many branches are behind `ERROR`; this file doubles as positive and negative coverage.
