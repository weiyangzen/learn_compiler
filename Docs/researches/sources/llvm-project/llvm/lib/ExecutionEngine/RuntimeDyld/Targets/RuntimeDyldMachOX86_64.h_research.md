# Research: sources/llvm-project/llvm/lib/ExecutionEngine/RuntimeDyld/Targets/RuntimeDyldMachOX86_64.h

Source group: `group-006339-620cba4c5685`
Grouped report: `Docs/researches/groups/group-006339-620cba4c5685_research.md`

## `sources/llvm-project/llvm/lib/ExecutionEngine/RuntimeDyld/Targets/RuntimeDyldMachOX86_64.h`
- Purpose: Mach-O/x86_64 target implementation with GOT-entry synthesis and subtractor relocation handling.
- Important symbols/configuration: `processRelocationRef`, `resolveRelocation`, `processGOTRelocation`, `processSubtractRelocation`; `getMaxStubSize()` is 8, used as GOT-entry storage in section stub space.
- Dependencies: `RuntimeDyldMachO`, Mach-O x86_64 relocation enums, section/object helpers.
- Integration role: rewrites signed/unsigned/branch relocations, turns `X86_64_RELOC_GOT` and `GOT_LOAD` into local synthetic GOT entries, and reconstructs paired subtractor relocations into `RelocationEntry::SectionPair`.
- Risks: PC-relative handling subtracts `FinalAddress + 4` for all PC-rel forms, so callers must have normalized addends correctly. GOT processing mutates `Value.Offset` and stores 8-byte entries in stub space, which is compact but easy to misread.
- Study notes: compared with ARM64 Mach-O, this backend is smaller because instruction encoding is mostly direct-width writes; the interesting part is GOT lowering rather than opcode patching.
