# Research: sources/llvm-project/clang/test/OpenMP/target_map_array_section_of_structs_with_nested_mapper_codegen.cpp

Source group: `group-005925-30f09505bf88`
Grouped report: `Docs/researches/groups/group-005925-30f09505bf88_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_map_array_section_of_structs_with_nested_mapper_codegen.cpp`
- **Purpose:** IR/codegen test for mapping a section `sa[0:2]` of an array of structs with nested mapper support.
- **Important symbols/configuration:** Similar to the full-array codegen test, but host lowering passes a pointer to `sa[0]` while still using mapper `.omp_mapper._ZTS1D.default`; the outlined region mutates `sa[1]`.
- **Dependencies/integration role:** Checks offload argument assembly, mapper table wiring, and the same generated `D`/`C` mapper helpers used for nested member decomposition.
- **Risks/study notes:** The host-side base/pointer difference versus whole-array mapping is the main point to study. The mapper body itself is structurally the same; the regression surface is in section base computation and size propagation.
