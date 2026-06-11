# Research: sources/llvm-project/llvm/lib/Target/BPF/MCTargetDesc/BPFMCCodeEmitter.cpp

Source group: `group-006495-89171e2e578e`
Grouped report: `Docs/researches/groups/group-006495-89171e2e578e_research.md`

## `sources/llvm-project/llvm/lib/Target/BPF/MCTargetDesc/BPFMCCodeEmitter.cpp`
Purpose: encodes BPF `MCInst` objects into machine bytes and records fixups. Key symbols: `getMachineOpValue`, `getMemoryOpValue`, `encodeInstruction`, endian-aware `SwapBits`, and generated `getBinaryCodeForInstr`; dependencies are MC fixups, register encodings, and TableGen emitter output. Integration role: handles special 16-byte `LD_imm64`/`LD_pseudo` layout and emits relocations for calls, labels, and section-relative immediates. Risks/study: big-endian encoding is nontrivial, non-`LD_imm64` immediates only warn on overflow, and expr operands are assumed to be symbol refs.
