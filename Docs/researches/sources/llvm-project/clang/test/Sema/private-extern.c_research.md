# Research: sources/llvm-project/clang/test/Sema/private-extern.c

Source group: `group-006056-8e97418c9a1a`
Grouped report: `Docs/researches/groups/group-006056-8e97418c9a1a_research.md`

## `sources/llvm-project/clang/test/Sema/private-extern.c`
C storage/linkage test around `__private_extern__`, `static`, and `extern`, both file scope and block scope. It checks conflicting declarations, block-scope linkage rules, initializer restrictions, and a few `FIXME` cases that still lack diagnostics. Integration role is linkage model correctness on Apple-flavored syntax.
