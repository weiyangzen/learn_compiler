# Research: sources/llvm-project/llvm/include/llvm/Demangle/ItaniumNodes.def

Source group: `group-006189-3d9d132520a2`
Grouped report: `Docs/researches/groups/group-006189-3d9d132520a2_research.md`

## `sources/llvm-project/llvm/include/llvm/Demangle/ItaniumNodes.def`
- Purpose: single X-macro list of every Itanium demangler AST node kind.
- Important symbols/configuration: each `NODE(...)` entry feeds multiple generated constructs in `ItaniumDemangle.h`, including `Node::Kind`, `Node::visit`, and `NodeKind<T>` specializations.
- Dependencies: requires the includer to define `NODE` first; otherwise it errors out. It has no standalone logic.
- Integration role: this file is the canonical registry that keeps enum values, visitor dispatch, and type-to-kind mapping synchronized across the Itanium demangler.
- Risks: adding/removing/renaming a node without updating this list breaks compile-time generation or runtime dispatch; ordering changes can matter anywhere code assumes enum stability within the generated switch tables.
- Study notes: when reviewing or extending the node hierarchy, diff this file against the concrete class declarations in `ItaniumDemangle.h` first.
