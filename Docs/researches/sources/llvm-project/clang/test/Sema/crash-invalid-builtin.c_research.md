# Research: sources/llvm-project/clang/test/Sema/crash-invalid-builtin.c

Source group: `group-006052-0bfafcec37e7`
Grouped report: `Docs/researches/groups/group-006052-0bfafcec37e7_research.md`

## `sources/llvm-project/clang/test/Sema/crash-invalid-builtin.c`
Purpose: crash/diagnostic regression for an invalid attempt to redeclare builtin `__builtin_isinf` as a varargs function-like declaration. It expects multiple parser/Sema errors but no crash.
Important symbols/config: single declaration `__builtin_isinf(...);`. Integration role: protects builtin redeclaration handling in malformed code. Risks/study notes: multiple diagnostics are expected from one line, so diagnostic sequencing matters.
