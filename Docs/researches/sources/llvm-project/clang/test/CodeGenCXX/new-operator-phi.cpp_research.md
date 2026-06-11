# Research: sources/llvm-project/clang/test/CodeGenCXX/new-operator-phi.cpp

Source group: `group-005791-4fdc352ebf46`
Grouped report: `Docs/researches/groups/group-005791-4fdc352ebf46_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/new-operator-phi.cpp`
Purpose: compile-only regression for `new X(x ? a() : b())`, historically problematic around PHI formation and placement of ctor arguments relative to allocation. Key symbols are `X::operator new`, `X(int)`, `a()`, `b()`, and `b(int)`. Dependencies/integration: ordinary new-expression lowering. Risks/study notes: no IR checks; success is absence of diagnostics/assertions.
