# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/R600AsmPrinter.cpp

Source group: `group-006452-d370a8f1b00d`
Grouped report: `Docs/researches/groups/group-006452-d370a8f1b00d_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/R600AsmPrinter.cpp`
- Purpose: emits R600 machine functions as assembly/object code plus `.AMDGPU.config` program info records.
- Important symbols: `createR600AsmPrinterPass`, `R600AsmPrinter::EmitProgramInfoR600`, `runOnMachineFunction`.
- Dependencies: `R600MachineFunctionInfo`, `R600Subtarget`, `R600RegisterInfo`, `R600Defines.h` register/config macros, ELF section helpers, `AsmPrinter`.
- Integration role: final lowering step for R600 machine code, responsible for shader resource register records, LDS allocation records for compute shaders, function alignment, and optional verbose comments.
- Risks/study notes: register scanning infers `MaxGPR` by raw hardware index and ignores >127; config register choice depends on both generation and calling convention; output is section-sensitive (`.AMDGPU.config`, optional `.AMDGPU.csdata`).
