# Research: sources/llvm-project/clang/lib/Tooling/Syntax/Mutations.cpp

Source group: `group-005009-8f97c4c16e5b`
Grouped report: `Docs/researches/groups/group-005009-8f97c4c16e5b_research.md`

## `sources/llvm-project/clang/lib/Tooling/Syntax/Mutations.cpp`
- Purpose: implements a small set of tree mutation primitives, currently focused on statement removal.
- Important symbols: internal `syntax::MutationsImpl::{addAfter, replace, remove}` use private tree links and `replaceChildRangeLowLevel`; public `syntax::removeStatement()` removes a statement directly from a compound block or replaces it with a synthesized empty statement elsewhere.
- Dependencies: `BuildTree.h`, `Nodes.h`, `Tree.h`, and `createEmptyStatement()` from synthesis.
- Integration: mutates syntax trees produced by `buildSyntaxTree()`, with later serialization handled by `computeReplacements()`.
- Risks: guarded almost entirely by assertions; only supports structurally safe removal cases; non-compound contexts degrade to `;`, which preserves parseability but may not preserve formatting or intent.
- Study notes: this file is intentionally minimal. The public API is much smaller than the internal low-level edit capability.
