# Research: sources/llvm-project/llvm/lib/Target/CSKY/MCTargetDesc/CSKYAsmBackend.cpp

Source group: `group-006497-f6db93fdfb38`
Grouped report: `Docs/researches/groups/group-006497-f6db93fdfb38_research.md`

## `sources/llvm-project/llvm/lib/Target/CSKY/MCTargetDesc/CSKYAsmBackend.cpp`
- Purpose: assembler backend for fixup definition, application, relaxation, and nop emission.
- Important symbols/configuration: `getFixupKindInfo`, `adjustFixupValue`, `fixupNeedsRelaxationAdvanced`, `evaluateFixup`, `applyFixup`, `mayNeedRelaxation`, `relaxInstruction`, and `shouldForceRelocation`.
- Dependencies: `CSKYFixupKinds.h`, relocation/fixup names from `CSKY` namespace, MC assembler fragments, and subtarget feature bits.
- Integration role: converts symbolic fixups into encoded bitfields, decides when branches and literal loads must relax, and chooses pseudo-to-real relaxed opcodes like `BR16 -> BR32`, `LRW16 -> LRW32`, `JBT16 -> JBT32/JBT_E`.
- Risks: this file encodes many ISA-specific layout quirks manually, especially split-field 16-bit `lrw` and constant-pool relocations relative to `AlignDown(PC, 4)`. Any mismatch with emitter/TableGen bit layouts causes broken binaries rather than obvious compiler errors.
- Study notes: `evaluateFixup` is unusually important; it pre-seeds PC-relative literal-load fixups to compensate for alignment semantics and assembler stretch, which is easy to miss when debugging relocation bugs.
