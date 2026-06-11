# Research: sources/llvm-project/llvm/include/llvm/TargetParser/X86TargetParser.h

Source group: `group-006242-48da60754e7d`
Grouped report: `Docs/researches/groups/group-006242-48da60754e7d_research.md`

## `sources/llvm-project/llvm/include/llvm/TargetParser/X86TargetParser.h`
Purpose/role: public x86 parser and feature-query interface, combining user-facing CPU parsing with builtin/multiversioning support metadata. Important symbols/configuration: enums `ProcessorVendors`, `ProcessorTypes`, `ProcessorSubtypes`, `ProcessorFeatures`, and `CPUKind`; exported APIs include `parseArchX86`, `parseTuneCPU`, `fillValidCPUArchList`, `getKeyFeature`, `getFeaturesForCPU`, `updateImpliedFeatures`, `getCpuSupportsMask`, and `getFeaturePriority`. Dependencies/integration: generated enums come from the `.def` file and must mirror compiler-rt/libgcc; callers use this header for `-march`/`-mtune` parsing, target dispatch validation, and builtin feature-mask computation. Risks/study notes: two naming layers coexist (`CPUKind` vs builtin-facing processor type/subtype enums), so alias/normalization behavior matters; support-mask ABI and feature-priority ordering are the key invariants to audit.
