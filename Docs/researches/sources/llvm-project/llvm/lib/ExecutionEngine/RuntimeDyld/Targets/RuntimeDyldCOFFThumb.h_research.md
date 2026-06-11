# Research: sources/llvm-project/llvm/lib/ExecutionEngine/RuntimeDyld/Targets/RuntimeDyldCOFFThumb.h

Source group: `group-006339-620cba4c5685`
Grouped report: `Docs/researches/groups/group-006339-620cba4c5685_research.md`

## `sources/llvm-project/llvm/lib/ExecutionEngine/RuntimeDyld/Targets/RuntimeDyldCOFFThumb.h`
- Purpose: COFF/Thumb relocation support for ARM Thumb code, including Thumb symbol flag propagation and relocation resolution that preserves ISA-selection semantics.
- Important symbols/configuration: `isThumbFunc(...)`; `getJITSymbolFlags` stores Thumb state in `JITSymbolFlags::TargetFlags`; relocation support for `ADDR32`, `ADDR32NB`, `SECTION`, `SECREL`, `MOV32T`, and several branch forms.
- Dependencies: `RuntimeDyldCOFF`, COFF object/section APIs, COFF ARM relocation enums.
- Integration role: ensures relocations targeting Thumb functions set the low ISA-selection bit and that MOVW/MOVT pairs are rewritten correctly for absolute addresses.
- Risks: branch relocations `BRANCH20T`, `BRANCH24T`, and `BLX23T` are parsed but explicitly unresolved (`llvm_unreachable("unimplemented relocation")`), so supported input is narrower than the parser suggests. There is also an apparent 2-byte write for `IMAGE_REL_ARM_SECREL` in the resolver despite comments saying 32-bit.
- Study notes: this file is a good example of how LLVM threads target-specific symbol metadata through `JITSymbolFlags` to influence relocation encoding later.
