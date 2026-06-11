# Research: sources/llvm-project/clang/lib/Tooling/Syntax/Tree.cpp

Source group: `group-005009-8f97c4c16e5b`
Grouped report: `Docs/researches/groups/group-005009-8f97c4c16e5b_research.md`

## `sources/llvm-project/clang/lib/Tooling/Syntax/Tree.cpp`
- Purpose: implements syntax node/tree storage, mutation-time child linking, invariants, dumping, and list utilities.
- Important symbols: `syntax::Node`, `syntax::Leaf`, `syntax::Tree`, `Tree::appendChildLowLevel/prependChildLowLevel/replaceChildRangeLowLevel`, `Node::dump()`, `dumpTokens()`, invariant checks, `findFirstLeaf()`, `findLastLeaf()`, `findChild()`, and `List` element/delimiter helpers.
- Dependencies: `Nodes.h`, token manager text access, and `BitVector` for pretty-print indentation.
- Integration: this is the core runtime representation manipulated by build, synthesis, mutation, and replacement code.
- Risks: low-level mutation APIs are assertion-heavy and require strict sibling/parent/role invariants; replacing a child range marks the ancestry as synthesized by clearing `Original`; list semantics depend on `NodeKind`-specific delimiter/termination rules.
- Study notes: `replaceChildRangeLowLevel()` is the central primitive for structural edits. Also note the distinction between `Original` and `CanModify`: a node can be original but unmodifiable if it has no stable spelled backing.
