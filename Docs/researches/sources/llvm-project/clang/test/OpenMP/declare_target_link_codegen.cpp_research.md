# Research: sources/llvm-project/clang/test/OpenMP/declare_target_link_codegen.cpp

Source group: `group-005847-492f56704025`
Grouped report: `Docs/researches/groups/group-005847-492f56704025_research.md`

## `sources/llvm-project/clang/test/OpenMP/declare_target_link_codegen.cpp`
- Purpose: host/device codegen test for `declare target link` semantics on external and static globals, including COFF offload-entry formatting.
- Important symbols/config: external `c`, static `d`, ref-pointer globals `c_decl_tgt_ref_ptr` and generated pointer for `d`, `maini1()` with two target regions, host/device `SIZES` and `MAPTYPES` arrays.
- Dependencies: offload entry generation, host/device reference-pointer protocol for linked globals, target kernel launching, triple-specific object format differences.
- Integration role: validates that `link` variables are represented as pointer indirections for device access rather than normal copied mappings.
- Risks/study notes: the contrast between host and device IR is the core lesson: host owns offload entries and map arrays, device sees null-initialized ref pointers resolved at runtime.
