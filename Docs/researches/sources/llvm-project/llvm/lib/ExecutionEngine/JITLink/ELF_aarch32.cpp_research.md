# Research: sources/llvm-project/llvm/lib/ExecutionEngine/JITLink/ELF_aarch32.cpp

Source group: `group-006332-235fce3fb8b3`
Grouped report: `Docs/researches/groups/group-006332-235fce3fb8b3_research.md`

## `sources/llvm-project/llvm/lib/ExecutionEngine/JITLink/ELF_aarch32.cpp`
- Purpose: ARM/Thumb ELF JITLink backend for 32-bit AArch32, covering graph creation, relocation decoding, fixup application, and default pass setup.
- Important symbols/config: `getJITLinkEdgeKind` / `getELFRelocationType` map ELF relocations to `aarch32::EdgeKind_aarch32`; `ELFLinkGraphBuilder_aarch32` overrides `makeTargetFlags` and `getRawOffset` to strip the Thumb bit from function symbol values while preserving callable-mode metadata via `aarch32::ThumbSymbol`.
- Dependencies: `aarch32::applyFixup`, `aarch32::readAddend`, `aarch32::ArmConfig`, `ARMTargetParser`, `ObjectFile::createELFObjectFile`, plus generic `JITLinkGeneric` and `ELFLinkGraphBuilder`.
- Integration role: `createLinkGraphFromELFObject_aarch32` derives target config from the ELF triple/ARM build attrs, chooses LE vs BE ELF type, and builds the graph; `link_ELF_aarch32` installs mark-live and arch-specific stub/GOT passes based on `ArmCfg.Stubs`.
- Risks: only `SHT_REL` relocations are supported; unsupported ARM relocations error immediately; `R_ARM_TARGET1` is mode-dependent via `ArmCfg.Target1Rel`; `StubsFlavor::Undefined` is assumed impossible after config resolution.
- Study notes: addends are implicit and read from instruction/data contents, unlike RELA-based backends. Thumb-function handling is the key ABI detail here.
