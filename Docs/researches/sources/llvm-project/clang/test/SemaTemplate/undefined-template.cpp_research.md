# Research: sources/llvm-project/clang/test/SemaTemplate/undefined-template.cpp

Source group: `group-006096-c10e9f7e65af`
Grouped report: `Docs/researches/groups/group-006096-c10e9f7e65af_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/undefined-template.cpp`
Purpose: warning coverage for required instantiations of declared-but-undefined template entities under `-Wundefined-func-template`. `C1` and nested `C2` expose static vars, functions, members, member templates, and extern-template declarations to show when warnings are suppressed versus emitted. Risks/study: explicit-instantiation declarations as suppression mechanism, nested-template cases, and the `system_header` include path that should not spuriously warn.
