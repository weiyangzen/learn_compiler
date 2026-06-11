# Research: sources/llvm-project/llvm/include/llvm/TargetParser/CSKYTargetParser.h

Source group: `group-006242-48da60754e7d`
Grouped report: `Docs/researches/groups/group-006242-48da60754e7d_research.md`

## `sources/llvm-project/llvm/include/llvm/TargetParser/CSKYTargetParser.h`
Purpose/role: public CSKY parser interface plus the canonical enum/table definitions generated from the `.def` file. Important symbols/configuration: `ArchExtKind` and `MultiArchExtKind` are bitmask vocabularies for CSKY capabilities; `CSKYFPUKind`, `ArchKind`, `ExtName`, `CpuNames`, `FPUName`, and `ArchNames` define the static lookup tables exposed through functions like `parseArch`, `parseCPUArch`, `getDefaultExtensions`, and `getExtensionFeatures`. Dependencies/integration: depends on `Triple.h`, `StringRef`, `SmallVectorImpl`, and the `.def` tables; this header is the stable surface other LLVM components use to normalize CSKY `-mcpu`/`-march`/`-mattr` inputs. Risks/study notes: several comments note “FIXME: TableGen this”, showing hand-maintained tables; composite masks mix `AEK_*` and `MAEK_*`, so readers should verify whether a given bit represents a primitive feature or an implied bundle.
