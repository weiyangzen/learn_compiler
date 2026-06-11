# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/MCTargetDesc/R600MCCodeEmitter.cpp

Source group: `group-006452-d370a8f1b00d`
Grouped report: `Docs/researches/groups/group-006452-d370a8f1b00d_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/MCTargetDesc/R600MCCodeEmitter.cpp`
- Purpose: encodes R600/R700/Evergreen/Cayman MC instructions into little-endian binary words.
- Important symbols: `R600MCCodeEmitter::encodeInstruction`, `getMachineOpValue`, `getHWReg`, `emit`, and generated `getBinaryCodeForInstr`.
- Dependencies: `R600Defines.h` macros (`IS_VTX`, `IS_TEX`, `HAS_NATIVE_OPERANDS`, `HW_REG_MASK`), `MCFixup::create(..., FK_SecRel_4)` for expression operands, and generated emitter tables.
- Integration role: core object-code emission path for the R600 backend, including special multiword packing for VTX and TEX instructions.
- Risks/study notes: some pseudo/control opcodes are silently skipped (`RETURN`, `FETCH_CLAUSE`, `ALU_CLAUSE`, `BUNDLE`, `KILL`); literal-expression fixups assume section-relative rodata placement at code end; OP1/OP2 opcode bit reshuffling is architecture-specific and easy to overlook.
