# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/SIPeepholeSDWA.cpp

Source group: `group-006461-059549c4fb5c`
Grouped report: `Docs/researches/groups/group-006461-059549c4fb5c_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/SIPeepholeSDWA.cpp`
- Purpose: machine peephole pass that converts ordinary vector instruction patterns into SDWA (sub-dword addressing) forms, and composes existing SDWA selections across producer/consumer chains.
- Important symbols:
  - Matching framework: abstract `SDWAOperand`, concrete `SDWASrcOperand`, `SDWADstOperand`, `SDWADstPreserveOperand`.
  - Pattern discovery: `matchSDWAOperand()` recognizes shifts, bitfield extracts, masking, and `v_or_b32` preserve patterns.
  - Conversion pipeline: `createSDWAVersion()`, `convertToSDWA()`, `legalizeScalarOperands()`.
  - Precanonicalization helpers: `pseudoOpConvertToVOP2()` and `convertVcndmaskToVOP2()`.
- Dependencies: `GCNSubtarget`, `SIInstrInfo`, `SIRegisterInfo`, `MachineRegisterInfo`, AMDGPU SDWA enums/opcode mappers, and `Statistic` counters.
- Integration role: late machine optimization exploiting SDWA hardware forms to avoid explicit shift/mask/or instructions and reduce instruction count. Iterates per block until no more conversions appear.
- Risks/study notes: selection-composition logic is subtle, especially with existing SDWA operands, tied preserve operands, MAC/FMAs, and modifier encoding limits (`NEG` vs `SEXT`). The pass aggressively clears kill flags after rewrites to avoid stale liveness metadata. Scalar/immediate legalization is necessary because converted SDWA instructions have tighter operand constraints.
