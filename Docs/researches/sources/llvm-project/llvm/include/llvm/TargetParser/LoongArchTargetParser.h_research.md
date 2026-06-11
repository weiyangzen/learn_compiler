# Research: sources/llvm-project/llvm/include/llvm/TargetParser/LoongArchTargetParser.h

Source group: `group-006242-48da60754e7d`
Grouped report: `Docs/researches/groups/group-006242-48da60754e7d_research.md`

## `sources/llvm-project/llvm/include/llvm/TargetParser/LoongArchTargetParser.h`
Purpose/role: public parser surface for validating LoongArch arch/CPU/feature names and expanding arch presets into feature lists. Important symbols/configuration: `FeatureKind` is a `uint32_t` bitmask of ISA capabilities, `FeatureInfo`/`ArchInfo` are the schema types, and exported functions include `isValidArchName`, `isValidFeatureName`, `getArchFeatures`, `isValidCPUName`, `fillValidCPUList`, and `getDefaultArch`. Dependencies/integration: pulls enum values from the `.def` file and depends on `Triple.h`, `StringRef`, `SmallVectorImpl`, and `std::vector`; callers use it to translate user-facing `-march`/`-mcpu` spelling into backend feature switches. Risks/study notes: there is no CPU table visible here, only APIs; note that “CPU name” validation is separate from arch validation, so implementations may enforce stricter tuning-name rules than the arch table suggests.
