# Research: sources/llvm-project/clang/test/SemaCXX/attr-annotate-ast.cpp

Source group: `group-006062-193b181b3432`
Grouped report: `Docs/researches/groups/group-006062-193b181b3432_research.md`

## `sources/llvm-project/clang/test/SemaCXX/attr-annotate-ast.cpp`
Purpose: AST-dump golden test for `[[clang::annotate]]` on declarations, statements, and labels, including template instantiation. Important symbols are `f`, `g<T>`, `h`, and the `CHECK` expectations for `AnnotateAttr` placement and implicitness. Integration role is AST representation fidelity for annotations.
