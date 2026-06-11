# Research: sources/llvm-project/llvm/lib/CodeGen/MIR2Vec.cpp

Source group: `group-006286-448d244b8d63`
Grouped report: `Docs/researches/groups/group-006286-448d244b8d63_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/MIR2Vec.cpp`
- Purpose: implements MIR2Vec vocabulary handling and symbolic MIR embedding generation, plus printer/analysis passes.
- Important symbols/configuration: command-line options `mir2vec-vocab-path`, `mir2vec-opc-weight`, `mir2vec-common-operand-weight`, `mir2vec-reg-operand-weight`, `mir2vec-kind`, `mir2vec-print-all-vocab-entries`. Core classes/functions: `MIRVocabulary`, `extractBaseOpcodeName`, `buildCanonicalOpcodeMapping`, `buildRegisterOperandMapping`, `generateStorage`, `MIR2VecVocabProvider::readVocabulary`, `MIREmbedder`, `SymbolicMIREmbedder`.
- Dependencies: JSON vocab parsing via `ir2vec::VocabStorage`, `MachineModuleInfo`, `TargetInstrInfo`, `TargetRegisterInfo`, `MachineRegisterInfo`, depth-first traversal of reachable MBBs, and regex-based opcode canonicalization.
- Integration role: ML/representation-learning support for MIR, turning instructions/blocks/functions into embedding vectors using a precomputed vocabulary keyed by canonicalized opcodes and operand classes.
- Risks: missing vocab entries silently become zero vectors and only increment `MIRVocabMissCounter`; that can hide coverage gaps. Base-opcode extraction is deliberately simplistic and documented as imperfect for some target naming schemes.
- Study notes: separate the system into vocabulary construction/parsing vs embedding consumption. Symbolic mode simply sums opcode and operand vectors; there is no learned context model here.
