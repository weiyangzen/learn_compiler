# Research: sources/llvm-project/clang/test/CodeGen/attr-weak-import.c

Source group: `group-005753-c2a9a2cb9504`
Grouped report: `Docs/researches/groups/group-005753-c2a9a2cb9504_research.md`

## `sources/llvm-project/clang/test/CodeGen/attr-weak-import.c`
Purpose: tests Darwin `weak_import` merging across declarations and definitions for variables. Symbols `A`..`E` cover cases where weak import is present before/after the definition or only on extern redeclarations, and checks ensure definitions still materialize as globals where expected. Integration is Mach-O linkage semantics; study note is that the test mainly guards against duplicated or suppressed symbol emission.
