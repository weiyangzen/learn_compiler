# Research: sources/llvm-project/llvm/lib/Target/ARM/MCTargetDesc/ARMMCCodeEmitter.cpp

Source group: `group-006489-2afecae6cba2`
Grouped report: `Docs/researches/groups/group-006489-2afecae6cba2_research.md`

## `sources/llvm-project/llvm/lib/Target/ARM/MCTargetDesc/ARMMCCodeEmitter.cpp`
- Purpose: ARM/Thumb MC layer encoder that turns `MCInst` into final instruction bits and emits relocation fixups when operands cannot be resolved immediately.
- Core class: `ARMMCCodeEmitter : MCCodeEmitter`, parameterized by `MCInstrInfo`, `MCContext`, and target endianness. `encodeInstruction` is the top-level emission path and delegates opcode-specific encoding to TableGen-generated `getBinaryCodeForInstr`.
- Important helpers: `getMachineOpValue`, `EncodeAddrModeOpValues`, many `get*OpValue` methods for branch targets, ADR forms, Thumb IT/VPT masks, ARM/Thumb/MVE/NEON/VFP addressing modes, shift encodings, register lists, and immediate packing. `addFixup` centralizes `MCFixup` creation and decides `PCRel`.
- Dependencies: heavily tied to `ARMAddressingModes.h`, `ARMBaseInfo.h`, `ARMFixupKinds.h`, `ARMMCAsmInfo.h`, MC core types, and generated `ARMGenMCCodeEmitter.inc`. Uses `MCSubtargetInfo` feature bits to switch between ARM, Thumb, Thumb2, MVE, Mach-O, etc.
- Integration role: sits between parsed/assembled `MCInst` and object writers. Its fixup kinds are consumed later by ELF/Mach-O/COFF backends; its register encodings and bit layouts must match TableGen descriptions and ABI/object-format relocation semantics.
- Notable behavior: Thumb BL/BLX encodings rewrite sign bits (`encodeThumbBLOffset`); NEON/VFP post-encoders patch ARM encodings into Thumb2 forms; Q-register encoding differs between NEON and MVE; PC-relative constant-pool/reference cases increment `MCNumCPRelocations`.
- Risks: many encoders assume prevalidated operands and use `assert`/`llvm_unreachable`; several comments note FIXME-level design debt where complex operands should have been pre-encoded earlier, especially around signed-zero distinctions and Thumb2 scaled immediates. A mismatch between fixup kind choice and object writer support will surface later as relocation failures.
- Study notes: follow `encodeInstruction` -> `getBinaryCodeForInstr` -> specific `get*OpValue` method for any opcode family. Pay attention to `TSFlags`/subtarget feature gating and to places where immediates are encoded as magnitude plus separate add/sub bit.
