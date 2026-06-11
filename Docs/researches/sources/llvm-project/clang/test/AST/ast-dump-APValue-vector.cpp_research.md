# Research: sources/llvm-project/clang/test/AST/ast-dump-APValue-vector.cpp

Source group: `group-005014-167549e6fa97`
Grouped report: `Docs/researches/groups/group-005014-167549e6fa97_research.md`

## `sources/llvm-project/clang/test/AST/ast-dump-APValue-vector.cpp`
Purpose: checks APValue dumping for fixed-size vector constants, including zero-filling for partially initialized vectors. `Test()` defines `v1i`, `v4i`, `v5i`, `v8i`, `v9i` using `vector_size` attributes and verifies how element groups are printed. Integration is vector constant evaluation/printing; risk is target-independent but format-sensitive because long vectors use grouped `elements` and trailing `element`.
