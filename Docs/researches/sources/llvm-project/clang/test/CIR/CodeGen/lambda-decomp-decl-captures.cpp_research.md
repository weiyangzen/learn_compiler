# Research: sources/llvm-project/clang/test/CIR/CodeGen/lambda-decomp-decl-captures.cpp

Source group: `group-005059-cbbde0b53228`
Grouped report: `Docs/researches/groups/group-005059-cbbde0b53228_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/lambda-decomp-decl-captures.cpp`
- Purpose: verifies lambda capture lowering for C++20 structured bindings from arrays and structs, including nested lambdas.
- Important symbols/configuration: `array`, `Struct`, `StructNested`; capture fields named `first`, `second`, `third`, `fourth`; by-value captures become value fields, by-reference captures become pointer fields loaded then dereferenced.
- Dependencies/integration: depends on C++20 structured binding semantics and lambda closure layout; CIR uses `cir.get_member` with named fields and LLVM uses GEPs into anonymous closure records.
- Risks/study notes: the main semantic seam is value-vs-reference capture encoding for decomposition bindings, especially when nested lambdas must capture already-decomposed names rather than the original aggregate.
