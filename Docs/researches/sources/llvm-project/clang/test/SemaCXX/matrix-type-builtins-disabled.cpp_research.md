# Research: sources/llvm-project/clang/test/SemaCXX/matrix-type-builtins-disabled.cpp

Source group: `group-006074-511779539651`
Grouped report: `Docs/researches/groups/group-006074-511779539651_research.md`

## `sources/llvm-project/clang/test/SemaCXX/matrix-type-builtins-disabled.cpp`
- `Purpose / integration`: Negative test proving matrix builtins require `-fenable-matrix`.
- `Key points`: `__builtin_matrix_column_major_load` is used without the flag and must emit the extension-disabled error. It guards accidental exposure of builtin matrix types in ordinary C++ mode.
