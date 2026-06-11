# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/R600MCInstLower.cpp

Source group: `group-006453-2bc8ebd31b92`
Grouped report: `Docs/researches/groups/group-006453-2bc8ebd31b92_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/R600MCInstLower.cpp`
- Purpose: final MIR-to-MC lowering and emission path for R600 asm/code emission.
- Key symbols: local `R600MCInstLower`, `R600AsmPrinter::emitInstruction`, `R600AsmPrinter::lowerConstant`.
- Behavior:
  - `lower` copies opcode and explicit operands from `MachineInstr` to `MCInst` using shared AMDGPU operand lowering.
  - `emitInstruction` verifies subtarget predicates, asks `R600InstrInfo::verifyInstruction`, emits bundle contents instruction-by-instruction, and streams non-bundles as MCInsts.
  - `lowerConstant` special-cases addrspace casts before falling back to generic constant lowering.
- Dependencies: `AMDGPUMCInstLower`, `R600AsmPrinter`, `R600MCTargetDesc`, `R600Subtarget`.
- Integration role: last backend stage before encoding/streaming; catches illegal MIR late and flattens instruction bundles for output.
- Risks: bundle emission relies on iterating bundled inner instructions rather than emitting the bundle header itself; any bundle-format assumption changes here would matter. Verification only emits an error message; downstream behavior depends on the wider asm printer/error policy.
- Study notes: pair this with the encoding word definitions in `R600InstrFormats.td` to connect MIR operands to final binary fields.
