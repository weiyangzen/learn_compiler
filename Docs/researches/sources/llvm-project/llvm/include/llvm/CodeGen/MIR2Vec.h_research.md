# Research: sources/llvm-project/llvm/include/llvm/CodeGen/MIR2Vec.h

Source group: `group-006174-b1a454626014`
Grouped report: `Docs/researches/groups/group-006174-b1a454626014_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/MIR2Vec.h`
- Purpose: MIR embedding framework, with vocabulary construction (`MIRVocabulary`), embedding generation (`MIREmbedder`/`SymbolicMIREmbedder`), and legacy pass wrappers/printers.
- Important symbols/configuration: `MIR2VecKind`, CLI weights `OpcWeight/CommonOperandWeight/RegOperandWeight`, vocabulary sections for opcodes/common operands/physregs/virtregs, `MIR2VecVocabProvider`, and factory methods for dummy/test vocabularies.
- Dependencies/integration: combines `IR2Vec`, `MachineModuleInfo`, `TargetInstrInfo`, `TargetRegisterInfo`, `MachineRegisterInfo`, machine operands/instructions/functions, and legacy PM plumbing.
- Risks/study notes: stack registers currently map to zero embeddings with TODOs; vocabulary canonicalization collapses target opcode naming into base names, so understanding embedding stability requires following that mapping logic.
