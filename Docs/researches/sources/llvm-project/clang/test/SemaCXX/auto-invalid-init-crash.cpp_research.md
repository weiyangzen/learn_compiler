# Research: sources/llvm-project/clang/test/SemaCXX/auto-invalid-init-crash.cpp

Source group: `group-006063-8554e8880875`
Grouped report: `Docs/researches/groups/group-006063-8554e8880875_research.md`

## `sources/llvm-project/clang/test/SemaCXX/auto-invalid-init-crash.cpp`
Purpose: crash regression for mixed `auto` declarators where deduction disagrees across declarators and a reference binds to a braced-init-list. Integration role is error recovery without AST corruption.
