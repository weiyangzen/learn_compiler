# Research: sources/llvm-project/clang/test/CodeGen/fp-template.cpp

Source group: `group-005767-51fcee18b3f6`
Grouped report: `Docs/researches/groups/group-005767-51fcee18b3f6_research.md`

## `sources/llvm-project/clang/test/CodeGen/fp-template.cpp`
Purpose: tests that FP environment pragmas captured around template definitions affect instantiated IR correctly, even with delayed template parsing. Important symbols are `templ_01`, `templ_02`, `templ_03`, `func_01..03`, and `PR63542::stable_sort`; checks cover constrained add/sub, `strictfp` attributes, and preservation of rounding mode at definition time. Dependencies are `#pragma STDC FENV_ACCESS`, `FENV_ROUND`, C++ templates, and `-fdelayed-template-parsing`. Risks are particularly in delayed parsing: the file explicitly checks that later pragmas do not retroactively contaminate earlier template bodies.
