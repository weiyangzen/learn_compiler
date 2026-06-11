# Research: sources/llvm-project/clang/test/SemaCXX/do-while-scope.cpp

Source group: `group-006072-c8e5acb67a61`
Grouped report: `Docs/researches/groups/group-006072-c8e5acb67a61_research.md`

## `sources/llvm-project/clang/test/SemaCXX/do-while-scope.cpp`
- Purpose: regression test for scope handling in `do` statements where the loop body is a declaration statement.
- Important configuration: single `-verify` run with `expected-no-diagnostics`.
- Important symbols: `test()` declares outer `int x;` and inner `do int x; while (1);`.
- Dependencies/integration: exercises parser + scope management in statement semantics, specifically whether the declaration inside the `do` body creates a distinct scope.
- Risks/study notes: tiny but valuable regression test; if statement-scoping rules change, this catches accidental shadowing diagnostics or parse failures.
