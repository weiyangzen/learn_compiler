# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/R600InstrInfo.h

Source group: `group-006453-2bc8ebd31b92`
Grouped report: `Docs/researches/groups/group-006453-2bc8ebd31b92_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/R600InstrInfo.h`
- Purpose: public interface for the R600 instruction-info subsystem.
- Key contents:
  - `R600InstrFlags` high-bit markers for pseudo register loads/stores.
  - `R600InstrInfo` API for classification, clause legality, branches/predication, indirect addressing, instruction building, operand lookup, and flag mutation.
  - `BankSwizzle` enum exposing the hardware swizzle search space.
  - declaration of `R600::getLDSNoRetOp`.
- Dependencies: generated `R600GenInstrInfo.inc`, `R600RegisterInfo`.
- Integration role: documents what the rest of the backend may ask about instructions versus what is table-driven.
- Risks: several APIs expose raw operand indices/op-name assumptions; callers can easily misuse them if instruction layouts change.
- Study notes: good map for navigating `R600InstrInfo.cpp`; nearly every declared method has backend-wide consumers.
