# Research: sources/llvm-project/llvm/include/llvm/Transforms/Vectorize/SandboxVectorizer/SandboxVectorizer.h

Source group: `group-006248-10661c8c3b9e`
Grouped report: `Docs/researches/groups/group-006248-10661c8c3b9e_research.md`

## `sources/llvm-project/llvm/include/llvm/Transforms/Vectorize/SandboxVectorizer/SandboxVectorizer.h`
- Purpose: top-level new-PM function pass for the Sandbox Vectorizer.
- Important symbols: `SandboxVectorizerPass`, member analyses (`TTI`, `AA`, `SE`), pass-scope `Context`, pass-scope `FunctionPassManager FPM`, `allowFile`, `runImpl`, out-of-line special members.
- Dependencies/config: depends on SandboxIR context/pass manager and standard function analyses.
- Integration role: orchestrates an internal SandboxIR pipeline over selected functions/files.
- Risks: pass stores mutable pipeline/context state across runs; lifetime comments show this is required for callback registration but increases statefulness. `allowFile` indicates source-file filtering logic external to IR semantics.
- Study notes: comments explain an ABI/build workaround for shared-library builds; that is relevant if debugging linkage issues around SandboxIR passes.
