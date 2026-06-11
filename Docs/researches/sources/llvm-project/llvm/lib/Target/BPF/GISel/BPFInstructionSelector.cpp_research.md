# Research: sources/llvm-project/llvm/lib/Target/BPF/GISel/BPFInstructionSelector.cpp

Source group: `group-006495-89171e2e578e`
Grouped report: `Docs/researches/groups/group-006495-89171e2e578e_research.md`

## `sources/llvm-project/llvm/lib/Target/BPF/GISel/BPFInstructionSelector.cpp`
Purpose: GlobalISel instruction selector wrapper around TableGen-generated match code. Important symbols: `BPFInstructionSelector`, generated predicate/temporary blocks from `BPFGenGlobalISel.inc`, and `selectImpl`; dependencies are `BPFInstrInfo`, `BPFRegisterBankInfo`, `BPFSubtarget`, and `InstructionSelector`. Integration role: if an instruction is still generic, it delegates to generated selection logic; already-selected opcodes pass through. Risk/study: there is no notable handwritten fallback or legalization-aware custom matching here.
