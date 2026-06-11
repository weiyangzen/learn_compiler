# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/MCTargetDesc/R600MCTargetDesc.h

Source group: `group-006452-d370a8f1b00d`
Grouped report: `Docs/researches/groups/group-006452-d370a8f1b00d_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/MCTargetDesc/R600MCTargetDesc.h`
- Purpose: declares R600 MC factory functions and exposes generated register/instruction/subtarget enums.
- Important symbols: `createR600MCCodeEmitter`, `createR600MCInstrInfo`, generated enum includes for register, instruction, scheduling, and subtarget info.
- Dependencies: generated `R600Gen*.inc` files.
- Integration role: public R600 MC target-description header consumed by printer, emitter, and pass code.
- Risks/study notes: as with the AMDGPU MC header, most semantics come from generated tables, so this header is an index more than an implementation.
