# Research: sources/llvm-project/clang/test/OpenMP/target_map_array_section_no_length_codegen.cpp

Source group: `group-005925-30f09505bf88`
Grouped report: `Docs/researches/groups/group-005925-30f09505bf88_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_map_array_section_no_length_codegen.cpp`
- **Purpose:** Codegen coverage for OpenMP 6.0 array-section syntax where the length is omitted, including pointer attachment and nested pointer sections.
- **Important symbols/configuration:** `array_section_no_length_map_clause(float *d, int index)` contains four `target` regions: `d[:]`, `d[2:]`, `f[index][:]`, and `f[index][index+1:]`. The checks validate static and dynamically patched `.offload_sizes*` and `.offload_maptypes*`.
- **Dependencies/integration role:** Exercises target lowering for base pointer entries, attach entries, literal/index captures, and dynamic size computation before `__tgt_target_kernel`.
- **Risks/study notes:** The dynamic final case is the most fragile: size entry 1 is rewritten from a template constant buffer after computing `(index+1)*4` clamped against `4`. Good file for understanding how omitted section lengths become zero-size or runtime-sized mappings.
