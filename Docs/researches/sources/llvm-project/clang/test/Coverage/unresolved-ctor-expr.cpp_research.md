# Research: sources/llvm-project/clang/test/Coverage/unresolved-ctor-expr.cpp

Source group: `group-005799-32cd21387a54`
Grouped report: `Docs/researches/groups/group-005799-32cd21387a54_research.md`

## `sources/llvm-project/clang/test/Coverage/unresolved-ctor-expr.cpp`
- Purpose: Regression test preventing a coverage-mapping crash on unresolved constructor expressions in templates.
- Important symbols/config: `T(std::initializer_list<int>, int = int())`, local incomplete `class C`, conditional expression `(0 ? T<C>{} : T<C>{})`.
- Dependencies/integration/risk: No output checks; success is “no crash, no diagnostics.” Study note: source-location preservation through unresolved template constructs is the core issue.
