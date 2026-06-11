# Research: sources/llvm-project/llvm/include/llvm/BinaryFormat/DXContainer.h

Source group: `group-006165-620dc1a005f1`
Grouped report: `Docs/researches/groups/group-006165-620dc1a005f1_research.md`

## `sources/llvm-project/llvm/include/llvm/BinaryFormat/DXContainer.h`
- Purpose: definition hub for the DXContainer/DXBC binary format, DXIL program headers, root-signature structures, PSV metadata, and related enum utilities.
- Important symbols: container structs (`Header`, `PartHeader`, `BitcodeHeader`, `ProgramHeader`), `PartType`, `FeatureFlags`, root-signature enums and accessors, PSV stage/resource/signature structs across versions (`PSV::v0`..`v3`), `RTS0` root-signature structs across versions, `CompilerVersionHeader`, plus helpers like `parsePartType`, `isDebugProgramPart`, `getShaderStage`.
- Configuration/data generation: many enums are generated from `DXContainerConstants.def`; bitmask enums use LLVM’s bitmask helpers and accessor tables return `ArrayRef<EnumEntry<...>>`.
- Dependencies: `DXContainerConstants.def`, `DXILABI.h`, `Triple`, byte-swap helpers, and LLVM error/enum infrastructure.
- Integration role: shared schema for reading/writing DXIL containers and interpreting shader metadata; `swapBytes()` methods show this header is meant for direct binary deserialization with explicit endianness correction.
- Risks: versioned structs (`v0`/`v1`/`v2`/`v3`, `RTS0::v1`/`v2`/`v3`) make compatibility handling nontrivial. Several unions require stage/version context to interpret safely, and there are validation helpers because raw numeric values are not self-authenticating.
- Study notes: the file separates container framing, shader metadata, and root-signature payloads cleanly. Follow the `swapBytes()` methods to see which fields are serialized and how callers are expected to consume them.
