# Research: sources/llvm-project/llvm/lib/Target/BPF/BPFTargetMachine.cpp

Source group: `group-006494-f88cd6d60e69`
Grouped report: `Docs/researches/groups/group-006494-f88cd6d60e69_research.md`

## `sources/llvm-project/llvm/lib/Target/BPF/BPFTargetMachine.cpp`
Defines target initialization, pass registration, pass-pipeline configuration, and pass-builder callbacks for the BPF backend. `LLVMInitializeBPFTarget` registers targets plus legacy/codegen passes; the constructor sets relocation/code model defaults, enables trap-unreachable behavior unless disabled, initializes asm info, and configures DWARF relocation behavior. `BPFPassConfig` inserts BPF-specific IR passes (`BPFCheckAndAdjustIR`, preserve-static-offset, CORE, DI-type, peepholes), SelectionDAG ISel, MI simplification, pre-emit legality/peepholes, and GlobalISel stages. This file is the orchestration layer: if codegen behavior seems “mysterious,” the answer is often in pass order here, especially around verifier-preserving IR transforms before and after inlining/unrolling.
