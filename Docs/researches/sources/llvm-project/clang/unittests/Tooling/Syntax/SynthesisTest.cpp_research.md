# Research: sources/llvm-project/clang/unittests/Tooling/Syntax/SynthesisTest.cpp

Source group: `group-006131-f20586dca297`
Grouped report: `Docs/researches/groups/group-006131-f20586dca297_research.md`

## `sources/llvm-project/clang/unittests/Tooling/Syntax/SynthesisTest.cpp`
- Purpose: tests synthesized syntax-node creation and deep-copy utilities independent of parsing real source.
- Important symbols: `SynthesisTest`, `treeDumpEqual(Node*, Dump)`, `createLeaf()`, `createTree()`, `deepCopyExpandingMacros()`, and `createEmptyStatement()`.
- Dependencies: uses `BuildTree.h` and `Nodes.h`, plus `TreeTestBase` to initialize `Arena` and token manager before creating detached synthesized nodes.
- Integration role: verifies builder helpers for constructing new syntax trees and for cloning original trees into modifiable synthesized form, including macro-expanded copies.
- Risks/limitations visible here: tests mostly assert dump shape and synthesized flags rather than semantic correctness after insertion into larger trees; `DeepCopy_Synthesized` explicitly notes missing independence/mutation checks.
- Study notes: useful for understanding the object model split between original tokens/nodes and detached synthesized copies.
