# Research: sources/llvm-project/clang/test/SemaCXX/warn-dangling-field.cpp

Source group: `group-006081-00ee8ed6f967`
Grouped report: `Docs/researches/groups/group-006081-00ee8ed6f967_research.md`

## `sources/llvm-project/clang/test/SemaCXX/warn-dangling-field.cpp`
Purpose: validates `-Wdangling-field` for constructors that bind reference or pointer members to stack parameters or temporaries, including aggregate/member/base lifetime-extension edge cases and template instantiation. Important symbols are `S`-`S8`, `X`, `Y`, `S5`-`S7`, and template `S4<T>`. Integration role: lifetime analysis for member initialization. Risks/study notes: constructor conversion operators can suppress warnings, while nested aggregate/base initialization can still fail due to insufficient lifetime extension.
