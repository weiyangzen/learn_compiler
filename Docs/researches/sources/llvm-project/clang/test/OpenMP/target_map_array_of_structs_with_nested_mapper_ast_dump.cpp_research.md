# Research: sources/llvm-project/clang/test/OpenMP/target_map_array_of_structs_with_nested_mapper_ast_dump.cpp

Source group: `group-005925-30f09505bf88`
Grouped report: `Docs/researches/groups/group-005925-30f09505bf88_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_map_array_of_structs_with_nested_mapper_ast_dump.cpp`
- **Purpose:** AST-dump test for nested mapper expansion when mapping an entire array of structs.
- **Important symbols/configuration:** `C` has `#pragma omp declare mapper(C s) map(to : s.a)`. `D` contains scalar members plus nested `C f`. `foo()` uses `#pragma omp target map(tofrom : sa)`.
- **Dependencies/integration role:** Uses `-ast-dump` plus `FileCheck` to confirm the synthesized `OMPDeclareMapperDecl` for `D` expands to `.e`, `.f`, and `.h`, with implicit mapper parameter `_s`.
- **Risks/study notes:** This is not a runtime test; it locks down AST shape. The key detail is that the nested `C` mapper causes `D`’s implicit mapper to include memberwise mapping entries rather than a flat byte copy.
