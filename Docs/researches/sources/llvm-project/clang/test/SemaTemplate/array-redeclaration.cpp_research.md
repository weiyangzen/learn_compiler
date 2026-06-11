# Research: sources/llvm-project/clang/test/SemaTemplate/array-redeclaration.cpp

Source group: `group-006092-20ff56c6bfdc`
Grouped report: `Docs/researches/groups/group-006092-20ff56c6bfdc_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/array-redeclaration.cpp`
Tests that array declarations with dependent bounds redeclare existing extern arrays correctly instead of inventing incompatible entities. `C<A>::foo1`, `foo3`, and `NS::{f,g}` cover dependent constant expressions, explicit instantiation, and incomplete array redeclarations in nested scopes. Integration-wise this guards canonicalization of array bounds in declarations.
