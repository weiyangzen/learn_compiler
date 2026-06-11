# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUMCInstLower.cpp

Source group: `group-006438-ba897a616267`
Grouped report: `Docs/researches/groups/group-006438-ba897a616267_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUMCInstLower.cpp`
- Purpose: lowers AMDGPU `MachineInstr` to `MCInst`, including pseudo expansion choices, symbol/relocation lowering, LDS absolute-address folding, and verbose asm/disassembly comments.
- Key symbols/deps/integration: `AMDGPUMCInstLower::lowerOperand`, `lower`, `lowerT16D16Helper`, `lowerT16FmaMixFP16`; `AMDGPUAsmPrinter::emitInstruction` uses it after validation and handles comments for pseudo/meta ops, block VGPR transfers, and VGPR-MSB state. It depends on `SIInstrInfo`, `AMDGPUInstPrinter`, `AMDGPUMachineFunctionInfo::getLDSAbsoluteAddress`, MC expr specifiers, and generated pseudo-lowering tables.
- Risks/study notes: pseudo lowering is partly ad hoc (`SI_CALL`, `S_SETPC_B64_return`, t16 helpers), emission behavior differs in verbose mode, and LDS absolute-address substitution is a critical backend contract with the LDS lowering pass.
