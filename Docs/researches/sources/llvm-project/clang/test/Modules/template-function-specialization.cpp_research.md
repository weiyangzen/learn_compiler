# Research: sources/llvm-project/clang/test/Modules/template-function-specialization.cpp

Source group: `group-005841-138995ee7dca`
Grouped report: `Docs/researches/groups/group-005841-138995ee7dca_research.md`

## `sources/llvm-project/clang/test/Modules/template-function-specialization.cpp`
- Purpose: verifies what function templates and explicit specializations are preserved/exported through C++20 BMI emission, including reduced BMI mode.
- Important symbols/configuration: in `foo.cppm`, `foo`, `foo2`, `foo3`, and exported `foo4`; `foo2` is deliberately not exported, `foo3<int>` is declared but not defined in the interface, and `REDUCED` changes expected behavior for `foo2`.
- Dependencies/integration: self-contained split-file test using `emit-module-interface`, `emit-reduced-module-interface`, and `Use.cpp` with `import foo`.
- Risks/study notes: distinguishes between non-exported declarations being merely invisible versus optimized out entirely in reduced BMI; useful for understanding what survives serialization.
