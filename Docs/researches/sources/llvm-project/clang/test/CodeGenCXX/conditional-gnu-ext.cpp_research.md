# Research: sources/llvm-project/clang/test/CodeGenCXX/conditional-gnu-ext.cpp

Source group: `group-005783-a6722e084f10`
Grouped report: `Docs/researches/groups/group-005783-a6722e084f10_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/conditional-gnu-ext.cpp`
Covers GNU omitted-middle `?:` across pointers, arrays, `_Complex`, lvalue references, class conversions, and temporary materialization. Key namespaces are `radar8446940`, `radar8453812`, `test3`, and `test4`; the main risks are double evaluation, wrong lvalue binding, and missing cleanup when the left operand is used as the selected value.
