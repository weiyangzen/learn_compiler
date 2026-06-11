# Research: sources/llvm-project/clang/test/Templight/templight-deduced-func.cpp

Source group: `group-006096-c10e9f7e65af`
Grouped report: `Docs/researches/groups/group-006096-c10e9f7e65af_research.md`

## `sources/llvm-project/clang/test/Templight/templight-deduced-func.cpp`
Purpose: verifies Templight trace events for deduced function template calls. `foo(T)` and `gvar = foo(0)` are used to check `DeducedTemplateArgumentSubstitution` and `TemplateInstantiation` begin/end entries. Integration role is instrumentation trace stability.
