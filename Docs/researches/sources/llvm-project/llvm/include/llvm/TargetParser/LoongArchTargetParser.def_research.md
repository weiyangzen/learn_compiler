# Research: sources/llvm-project/llvm/include/llvm/TargetParser/LoongArchTargetParser.def

Source group: `group-006242-48da60754e7d`
Grouped report: `Docs/researches/groups/group-006242-48da60754e7d_research.md`

## `sources/llvm-project/llvm/include/llvm/TargetParser/LoongArchTargetParser.def`
Purpose/role: X-macro table for LoongArch feature names and canonical arch presets. Important symbols/configuration: `LOONGARCH_FEATURE` enumerates individual `+feature` spellings, while `LOONGARCH_ARCH` maps arch names like `loongarch64`, `la464`, and `la664` to feature bundles such as `FK_LASX`, `FK_UAL`, and `FK_SCQ`. Dependencies/integration: included by `LoongArchTargetParser.h` to build enums and arch tables. Risks/study notes: the file is intentionally macro-driven and unguarded; manual feature bundles are compact but must stay aligned with any backend expectations for default ISA levels.
