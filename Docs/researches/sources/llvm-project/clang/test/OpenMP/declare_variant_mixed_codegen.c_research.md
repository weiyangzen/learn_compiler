# Research: sources/llvm-project/clang/test/OpenMP/declare_variant_mixed_codegen.c

Source group: `group-005848-8e1c4e85fa6e`
Grouped report: `Docs/researches/groups/group-005848-8e1c4e85fa6e_research.md`

## `sources/llvm-project/clang/test/OpenMP/declare_variant_mixed_codegen.c`
- Purpose: mixed host/GPU kind selection for C code where one base function has host and gpu variants.
- Important symbols/config: `dev`, `hst`, `base`; `foo()` calls `base` on host, inside `target`, and directly calls concrete variants for comparison; host and NVPTX device IR are checked separately.
- Dependencies/integration: split compilation with host IR file; verifies host-side outlined fallback region still calls host variant, while device kernel calls GPU variant and omits base emission.
- Risks/study notes: concise end-to-end illustration of target-region-dependent selection across compilation sides.
