# Research: sources/llvm-project/clang/test/OpenMP/target_map_array_section_of_structs_with_nested_mapper_ast_dump.cpp

Source group: `group-005925-30f09505bf88`
Grouped report: `Docs/researches/groups/group-005925-30f09505bf88_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_map_array_section_of_structs_with_nested_mapper_ast_dump.cpp`
- **Purpose:** AST-dump variant of the nested-mapper test, but for an explicit array section `sa[0:2]`.
- **Important symbols/configuration:** Same `C` and `D` definitions as the full-array AST test; the target region maps `sa [0:2]`.
- **Dependencies/integration role:** Confirms that sectioned array mapping still synthesizes the same implicit `D` mapper structure in the AST.
- **Risks/study notes:** The check intentionally focuses on the mapper declaration rather than the map expression itself. This means the regression target is “section mapping still selects the same nested mapper expansion.”
