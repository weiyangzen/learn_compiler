# Research: sources/llvm-project/llvm/include/llvm/TargetParser/RISCVISAInfo.h

Source group: `group-006242-48da60754e7d`
Grouped report: `Docs/researches/groups/group-006242-48da60754e7d_research.md`

## `sources/llvm-project/llvm/include/llvm/TargetParser/RISCVISAInfo.h`
Purpose/role: stateful model of a parsed RISC-V ISA string or feature set, including extension versions and implied properties. Important symbols/configuration: factory methods `parseArchString`, `parseNormalizedArchString`, `parseFeatures`, and `createFromExtMap`; query/serialization methods `toFeatures`, `hasExtension`, `toString`, `computeDefaultABI`; internal state includes `XLen`, `FLen`, `MinVLen`, `MaxELen`, `MaxELenFp`, and ordered extension map `Exts`. Dependencies/integration: builds on `RISCVISAUtils::OrderedExtensionMap`, `Expected`, `Error`, `StringMap`, and feature/version validation helpers; this is a higher-level parser than simple CPU-name lookup and likely feeds ABI, codegen, and diagnostics. Risks/study notes: versioned extension parsing and experimental-extension gates are correctness hotspots; private post-processing (`checkDependency`, `updateImplication`, `updateCombination`) indicates that raw parsed extensions are not sufficient until normalized and dependency-checked.
