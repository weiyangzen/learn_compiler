# Research: sources/llvm-project/clang/test/SemaTemplate/injected-class-name.cpp

Source group: `group-006094-6a74ef2acbdf`
Grouped report: `Docs/researches/groups/group-006094-6a74ef2acbdf_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/injected-class-name.cpp`
Purpose: covers injected-class-name semantics in templates, including using `X` as its own current instantiation, constructor-name confusion, redeclaration equivalence, and nested conflicting member names. Key symbols are `X<T>`, `X0`, `X1`, `pr6326::A`, and `ConflictingRedecl::Nested`; integration is name lookup/canonicalization, with risk in treating injected names as constructors vs template-ids.
