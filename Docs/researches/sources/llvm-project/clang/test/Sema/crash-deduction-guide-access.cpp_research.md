# Research: sources/llvm-project/clang/test/Sema/crash-deduction-guide-access.cpp

Source group: `group-006052-0bfafcec37e7`
Grouped report: `Docs/researches/groups/group-006052-0bfafcec37e7_research.md`

## `sources/llvm-project/clang/test/Sema/crash-deduction-guide-access.cpp`
Purpose: crash reproducer for C++17 deduction-guide / constructor access handling. The RUN line expects failure (`not %clang_cc1`) rather than specific diagnostics.
Important symbols/config: templates `Imp<U>` and `Cls<T>`, with `Cls` trying to call an inaccessible/ill-formed `Imp()` constructor. Integration role: ensures Clang reports an error instead of crashing. Risks/study notes: because it does not `-verify`, it is intentionally loose on exact diagnostics and focused on compiler robustness.
