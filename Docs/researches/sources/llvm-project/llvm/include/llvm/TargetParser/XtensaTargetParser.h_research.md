# Research: sources/llvm-project/llvm/include/llvm/TargetParser/XtensaTargetParser.h

Source group: `group-006242-48da60754e7d`
Grouped report: `Docs/researches/groups/group-006242-48da60754e7d_research.md`

## `sources/llvm-project/llvm/include/llvm/TargetParser/XtensaTargetParser.h`
Purpose/role: public Xtensa parser interface for CPU-name normalization and feature expansion. Important symbols/configuration: `CPUKind` is generated from the `.def` CPU table, `XtensaFeatureKind` is a `uint64_t` bitmask, and APIs are `parseCPUKind`, `getBaseName`, `getCPUFeatures`, and `fillValidCPUList`. Dependencies/integration: depends on `Triple.h`, `StringRef`, and `SmallVectorImpl`; it likely supports frontend `-mcpu` handling for Xtensa backends. Risks/study notes: no ABI/export annotations are present on the declarations, unlike many other parser headers, which may reflect intended linkage scope; `XF_NONE` and `XF_INVALID` are distinct sentinels, so consumers should not conflate “generic/no extra features” with parse failure.
