# Research: sources/llvm-project/llvm/lib/ExecutionEngine/RuntimeDyld/Targets/RuntimeDyldMachOAArch64.h

Source group: `group-006339-620cba4c5685`
Grouped report: `Docs/researches/groups/group-006339-620cba4c5685_research.md`

## `sources/llvm-project/llvm/lib/ExecutionEngine/RuntimeDyld/Targets/RuntimeDyldMachOAArch64.h`
- Purpose: Mach-O/AArch64 target implementation with explicit addend decoding/encoding, GOT-entry synthesis, subtractor handling, and instruction-level relocation patching.
- Important symbols/configuration: `decodeAddend`, `encodeAddend`, `processRelocationRef`, `processGOTRelocation`, `processSubtractRelocation`, `resolveRelocation`, `getRelocName`.
- Dependencies: `RuntimeDyldMachO`, Mach-O ARM64 relocation enums, endian/aligned integer helpers, `SignExtend64`, and `StubMap` reused here as a GOT-entry cache.
- Integration role: converts Mach-O ARM64 relocations into either direct section/symbol relocations or synthetic GOT entries placed in stub space, then rewrites `adrp/add/ldr/branch` instruction encodings during resolution.
- Risks: instruction validation is assert-heavy and assumes encodings match expected opcodes. `ARM64_RELOC_ADDEND` is consumed as a prefix relocation, so iterator handling must remain exact. GOT relocation handling reuses per-section stub space, which couples alignment and section sizing.
- Study notes: this is one of the most self-contained target implementations here. The paired `decodeAddend`/`encodeAddend` functions are the key to understanding how LLVM treats Mach-O’s implicit and explicit addends.
