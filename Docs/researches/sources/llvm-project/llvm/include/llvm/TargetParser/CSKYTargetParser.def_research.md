# Research: sources/llvm-project/llvm/include/llvm/TargetParser/CSKYTargetParser.def

Source group: `group-006242-48da60754e7d`
Grouped report: `Docs/researches/groups/group-006242-48da60754e7d_research.md`

## `sources/llvm-project/llvm/include/llvm/TargetParser/CSKYTargetParser.def`
Purpose/role: X-macro data source for CSKY target parsing; it centralizes FPU kinds, arch kinds, extension names, and CPU aliases/default extension masks so multiple declarations/tables stay synchronized. Important symbols/configuration: `CSKY_FPU`, `CSKY_ARCH`, `CSKY_ARCH_EXT_NAME`, and `CSKY_CPU_NAME` entries encode string-to-enum and string-to-feature-mask mappings, including composite masks like `CSKY::MAEK_3E3R2` and extension feature spellings like `+fpuv2_sf`. Dependencies/integration: consumed by `CSKYTargetParser.h` via repeated inclusion with different macro definitions; this is ABI-relevant because option parsing and emitted feature lists depend on these exact spellings and masks. Risks/study notes: ordering matters for FPU indexing, there is no include guard by design, and the large manual CPU matrix is prone to drift or inconsistent feature composition.
