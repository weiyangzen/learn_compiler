# Research: sources/llvm-project/clang/test/CXX/temp/temp.decls/temp.variadic/parameter-matching.cpp

Source group: `group-005099-ac3769052d48`
Grouped report: `Docs/researches/groups/group-005099-ac3769052d48_research.md`

## `sources/llvm-project/clang/test/CXX/temp/temp.decls/temp.variadic/parameter-matching.cpp`
Purpose: verifies template parameter pack redeclarations must match prior kind/pack-ness, and that out-of-line definitions reuse the same parameter-pack structure. The `X1t` / `X2t` families cover type, non-type, and template-template pack conflicts; `rdar8859985::X<T>::X(...)` checks matching for nested out-of-line constructor definitions.
