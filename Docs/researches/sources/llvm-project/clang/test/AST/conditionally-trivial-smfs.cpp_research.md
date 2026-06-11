# Research: sources/llvm-project/clang/test/AST/conditionally-trivial-smfs.cpp

Source group: `group-005032-fa165dc8303b`
Grouped report: `Docs/researches/groups/group-005032-fa165dc8303b_research.md`

## `sources/llvm-project/clang/test/AST/conditionally-trivial-smfs.cpp`
Large JSON AST regression for class-template specializations whose special member functions are conditionally defaulted, deleted, or user-provided via `requires`. It checks `definitionData` flags (`isTrivial`, `isLiteral`, `copyCtor`, `moveAssign`, etc.) across default/copy/move ctor and assignment cases; integration role is semantic classification of class properties, with high brittleness to JSON schema or trait computation changes.
