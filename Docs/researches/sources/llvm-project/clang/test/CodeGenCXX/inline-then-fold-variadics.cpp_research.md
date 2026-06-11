# Research: sources/llvm-project/clang/test/CodeGenCXX/inline-then-fold-variadics.cpp

Source group: `group-005787-17c2a56c9baa`
Grouped report: `Docs/researches/groups/group-005787-17c2a56c9baa_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/inline-then-fold-variadics.cpp`
- Purpose: end-to-end optimization test for wasm variadic expansion plus folding of simple `va_arg`-based templates.
- Important symbols/config: template helpers `first(...)` and `second(...)`; many `extern "C"` wrappers over scalar, vector, and struct arguments/results.
- Dependencies/integration: wasm target, clang `-O1`, then explicit `opt --passes='module(expand-variadics,default<O1>)'`; checks fully folded IR bodies and TBAA metadata.
- Risks/study notes: pipeline-sensitive integration test; useful for studying how variadic lowering and optimization interact for by-value aggregate/vector arguments.
