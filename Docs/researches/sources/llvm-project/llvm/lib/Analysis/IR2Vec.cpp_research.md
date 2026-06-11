# Research: sources/llvm-project/llvm/lib/Analysis/IR2Vec.cpp

Source group: `group-006253-dcace00363dd`
Grouped report: `Docs/researches/groups/group-006253-dcace00363dd_research.md`

## `sources/llvm-project/llvm/lib/Analysis/IR2Vec.cpp`
- Purpose: implements IR2Vec vocabulary loading plus symbolic and flow-aware embedding generation for functions, basic blocks, and instructions.
- Important symbols/config:
  - CLI knobs: `VocabFile`, `OpcWeight`, `TypeWeight`, `ArgWeight`, `IR2VecEmbeddingKind`.
  - Core data types: `Embedding`, `Embedder`, `SymbolicEmbedder`, `FlowAwareEmbedder`, `VocabStorage`, `Vocabulary`.
  - Analysis/pass entry points: `IR2VecVocabAnalysis::run`, `IR2VecPrinterPass`, `IR2VecVocabPrinterPass`.
  - Test helper: `Vocabulary::createDummyVocabForTest`.
- Dependencies:
  - JSON parsing via `llvm::json`, vocabulary file IO via `MemoryBuffer`.
  - CFG traversal via `depth_first(&F)`.
  - Pass manager integration through `AnalysisKey` and module passes.
- Integration role:
  - `IR2VecVocabAnalysis` provides a cached vocabulary object to other analyses.
  - `FunctionPropertiesAnalysis` in this work item consumes the cached vocabulary and uses `Embedder::create(...)` to accumulate BB/function embeddings.
- Risks/quirks visible here:
  - No default vocabulary exists yet; missing `--ir2vec-vocab-path` is fatal.
  - Missing vocab entries are silently replaced by zero vectors, only tracked through `VocabMissCounter` and debug output.
  - `FlowAwareEmbedder` can fall back to vocab embeddings when def instruction vectors are unavailable due to PHI cycles or block order; comments note this is a known approximation.
  - `Vocabulary::getVocabKeyForPredicate` uses a static mutable buffer, so repeated calls overwrite prior `StringRef` contents.
- Study notes:
  - Vocabulary storage is sectioned by opcode, canonical type, operand kind, and predicate, with offsets encoded by `Vocabulary`.
  - Symbolic embeddings sum opcode/type/operand embeddings directly; flow-aware embeddings try to substitute already-computed defining-instruction vectors for operands.
