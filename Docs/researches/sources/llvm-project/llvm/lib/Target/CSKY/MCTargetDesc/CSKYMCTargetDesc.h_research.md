# Research: sources/llvm-project/llvm/lib/Target/CSKY/MCTargetDesc/CSKYMCTargetDesc.h

Source group: `group-006498-bfdf92774216`
Grouped report: `Docs/researches/groups/group-006498-bfdf92774216_research.md`

## `sources/llvm-project/llvm/lib/Target/CSKY/MCTargetDesc/CSKYMCTargetDesc.h`
- Purpose: public MC-layer declarations for CSKY target construction and generated enum exposure.
- Important symbols: `createCSKYELFObjectWriter`, `createCSKYAsmBackend`, `createCSKYMCCodeEmitter`, and generated register/instruction/subtarget enums via `CSKYGen*.inc`.
- Dependencies: forward-declares MC classes to keep compile coupling low; includes `MCTargetOptions`.
- Integration role: shared header used by MC target-description implementation and other CSKY backend components that need MC constructors or generated enums.
- Risks/study notes: duplicate forward declaration of `MCRegisterInfo` is harmless but noisy; real behavior lives in generated includes and corresponding `.cpp` files.
