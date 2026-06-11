# Research: sources/llvm-project/llvm/lib/ExecutionEngine/RuntimeDyld/Targets/RuntimeDyldELFMips.cpp

Source group: `group-006339-620cba4c5685`
Grouped report: `Docs/researches/groups/group-006339-620cba4c5685_research.md`

## `sources/llvm-project/llvm/lib/ExecutionEngine/RuntimeDyld/Targets/RuntimeDyldELFMips.cpp`
- Purpose: ELF/MIPS relocation evaluation and application for O32, N32, and N64 ABIs.
- Important symbols/configuration: top-level `resolveRelocation`; `evaluateRelocation` / `applyRelocation` split for N32; `evaluateMIPS32Relocation`; `evaluateMIPS64Relocation`; `applyMIPSRelocation`; ABI-specific resolvers `resolveMIPSO32Relocation`, `resolveMIPSN32Relocation`, `resolveMIPSN64Relocation`.
- Dependencies: `RuntimeDyldELFMips.h`, ELF relocation constants, base-class GOT helpers (`SectionToGOTMap`, `getSectionLoadAddress`, `getGOTEntrySize`, `readBytesUnaligned`, `writeBytesUnaligned`).
- Integration role: implements the hardest ELF special case in this subset: multi-stage MIPS relocation semantics, including GOT-page calculations, GP-relative relocations, and multi-reloc N64 sequences (`r_type`, `r_type2`, `r_type3`).
- Risks: correctness depends on ABI mode flags set elsewhere, deferred multi-part relocations, and exact bit masking/sign handling. GOT initialization is side-effectful during evaluation for `CALL16`, `GOT_DISP`, and `GOT_PAGE`.
- Study notes: this file separates “compute relocated value” from “patch instruction bits,” which is useful for studying MIPS’s compositional relocation model. Watch how N64 chains multiple relocation subtypes through a single final write.
