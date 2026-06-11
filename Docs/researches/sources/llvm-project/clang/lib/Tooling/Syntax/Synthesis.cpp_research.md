# Research: sources/llvm-project/clang/lib/Tooling/Syntax/Synthesis.cpp

Source group: `group-005009-8f97c4c16e5b`
Grouped report: `Docs/researches/groups/group-005009-8f97c4c16e5b_research.md`

## `sources/llvm-project/clang/lib/Tooling/Syntax/Synthesis.cpp`
- Purpose: synthesizes modifiable syntax nodes and leaves, including deep-copy operations that expand macros.
- Important symbols: `FactoryImpl` exposes private hooks for marking nodes modifiable, low-level child insertion, and lexing in-memory buffers; `createLeaf()` lexes a spelling into exactly one token; `allocateTree()` is a large `NodeKind` factory; `createTree()` assembles children and roles; `deepCopyExpandingMacros()` clones a subtree using expanded-token text; `createEmptyStatement()` builds a synthesized `;`.
- Dependencies: `TokenBufferTokenManager::lexBuffer`, token spelling tables (`tok::getPunctuatorSpelling`, `getKeywordSpelling`), `BuildTree`/`Tree` internals.
- Integration: supplies synthesized nodes for mutation workflows. `Mutations.cpp` uses `createEmptyStatement()`, and clients can build brand-new syntax trees/leaves using this file.
- Risks: `createLeaf()` lexes from a scratch buffer and explicitly does not support digraphs or line continuations; `allocateTree()` must stay in sync with `NodeKind`; deep-copy expands macros instead of preserving original spelled forms.
- Study notes: this file is the mutation-time complement to `BuildTree.cpp`: one builds original/token-backed trees, the other builds editable/synthesized trees.
