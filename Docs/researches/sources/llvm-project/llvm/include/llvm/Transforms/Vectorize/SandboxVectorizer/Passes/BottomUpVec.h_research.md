# Research: sources/llvm-project/llvm/include/llvm/Transforms/Vectorize/SandboxVectorizer/Passes/BottomUpVec.h

Source group: `group-006248-10661c8c3b9e`
Grouped report: `Docs/researches/groups/group-006248-10661c8c3b9e_research.md`

## `sources/llvm-project/llvm/include/llvm/Transforms/Vectorize/SandboxVectorizer/Passes/BottomUpVec.h`
- Purpose: region pass implementing a simple bottom-up SandboxIR vectorizer seeded by an auxiliary slice.
- Important symbols: `BottomUpVec`, `vectorizeRec`, `emitVectors`, `tryVectorize`, `createVectorInstr`, `createShuffle`, `createPack`, `tryEraseDeadInstrs`, nested `ActionsVector`.
- Dependencies/config: consumes `InstrMaps`, `LegalityAnalysis`, region/analysis APIs, and SandboxIR values/instructions.
- Integration role: core code-generation pass in the sandbox pipeline; it walks upward from seeds, records vectorization actions, emits vectors/unpacks, and marks dead scalar code.
- Risks: comments explicitly state no profitability gating here; acceptance is deferred to later transaction/cost passes. Dead-instruction cleanup is opportunistic and may depend on external users being fully rewired.
- Study notes: `BottomUpInvocationCnt` and `DebugBndlCnt` indicate built-in debugging/force-stop support for miscompile isolation.
