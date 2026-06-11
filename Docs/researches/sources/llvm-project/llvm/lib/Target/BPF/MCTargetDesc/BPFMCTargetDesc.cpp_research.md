# Research: sources/llvm-project/llvm/lib/Target/BPF/MCTargetDesc/BPFMCTargetDesc.cpp

Source group: `group-006495-89171e2e578e`
Grouped report: `Docs/researches/groups/group-006495-89171e2e578e_research.md`

## `sources/llvm-project/llvm/lib/Target/BPF/MCTargetDesc/BPFMCTargetDesc.cpp`
Purpose: registers all BPF MC-layer components and provides branch analysis. Key symbols: creators for asm info/instr info/reg info/subtarget info/streamer/printer, `BPFMCInstrAnalysis::evaluateBranch`, and `LLVMInitializeBPFTargetMC`. Integration role: this is the MC wiring hub for `bpf`, `bpfel`, and `bpfeb`, including host-endian dispatch for the generic `bpf` target. Risks/study: generic-target behavior depends on host endianness, and branch-target computation assumes fixed-size 8-byte instruction units.
