# Research: sources/llvm-project/clang/test/Sema/array-parameter.cpp

Source group: `group-006046-001ddfd99e94`
Grouped report: `Docs/researches/groups/group-006046-001ddfd99e94_research.md`

## `sources/llvm-project/clang/test/Sema/array-parameter.cpp`
C++ counterpart for `-Warray-parameter`. It focuses on templates, explicit specialization with reference-to-array parameters, constant-expression extents, and member function templates where bounds should match exactly. Study note: unlike C, template substitution makes “same bound” reasoning more symbolic.
