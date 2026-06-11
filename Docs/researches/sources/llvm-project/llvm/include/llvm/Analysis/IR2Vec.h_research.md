# Research: sources/llvm-project/llvm/include/llvm/Analysis/IR2Vec.h

Source group: `group-006158-9c6244c84a84`
Grouped report: `Docs/researches/groups/group-006158-9c6244c84a84_research.md`

## `sources/llvm-project/llvm/include/llvm/Analysis/IR2Vec.h`
- Purpose: core IR2Vec embedding infrastructure: vocabulary loading/storage, embedding arithmetic, embedder interfaces, and module/function passes.
- Important symbols: `IR2VecKind`, `ir2vec::Embedding`, `VocabStorage`, `Vocabulary`, `Embedder`, `SymbolicEmbedder`, `FlowAwareEmbedder`, `IR2VecVocabAnalysis`, printer passes, and CLI options in `ir2vec` namespace.
- Dependencies: LLVM IR types/instructions, JSON parsing, `CommandLine`, analysis managers, optional file-backed vocabulary loading.
- Integration role: provides learned vector representations for instructions/basic blocks/functions and is also consumed by other analyses such as `FunctionPropertiesAnalysis` and potentially ML-based inlining.
- Risks/study notes: large API surface with both flat-index and section-based vocabulary concepts. The header documents canonicalization rules for types/operands/predicates, which are central to compatibility. Flow-aware embeddings cache per-instruction vectors and therefore need explicit invalidation after IR mutation.
