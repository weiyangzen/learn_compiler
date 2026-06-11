# Research: sources/llvm-project/clang/test/Sema/cxx-as-c.c

Source group: `group-006052-0bfafcec37e7`
Grouped report: `Docs/researches/groups/group-006052-0bfafcec37e7_research.md`

## `sources/llvm-project/clang/test/Sema/cxx-as-c.c`
Purpose: ensures C mode does not accept C++ constructor syntax and related constructs; it is a parser/Sema rejection test. The file intentionally writes C++ class syntax in a `.c` context.
Important symbols/config: `struct Foo` with `Foo(int n) : n_(n) {}` and `main() { Foo f; }`. Integration role: guards language-mode separation and error recovery. Risks/study notes: expected errors are intentionally vague (`1+`) because exact parser fallout can vary.
