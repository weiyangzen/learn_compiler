# Research: sources/llvm-project/clang/test/SemaCXX/template-ambiguous-overload.cpp

Source group: `group-006077-94f2e26d315d`
Grouped report: `Docs/researches/groups/group-006077-94f2e26d315d_research.md`

## `sources/llvm-project/clang/test/SemaCXX/template-ambiguous-overload.cpp`
Purpose: checks explicit instantiation is rejected when two function templates are ambiguous under partial ordering. Important symbols: namespace `n::f`, global `f`, `extern template void f<0>();`, and `template void f<0>();`. Dependencies/integration: overload resolution and explicit-instantiation candidate reporting. Risks/study notes: concise regression for template name lookup plus partial ordering ambiguity.
