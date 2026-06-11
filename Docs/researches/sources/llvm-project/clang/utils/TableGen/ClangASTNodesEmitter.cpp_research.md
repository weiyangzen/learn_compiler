# Research: sources/llvm-project/clang/utils/TableGen/ClangASTNodesEmitter.cpp

Source group: `group-006132-abd5d79d45ac`
Grouped report: `Docs/researches/groups/group-006132-abd5d79d45ac_research.md`

## `sources/llvm-project/clang/utils/TableGen/ClangASTNodesEmitter.cpp`
Purpose: emits `.inc` files enumerating AST node hierarchies and declaration contexts through preprocessor macros.
Important symbols: `ClangASTNodesEmitter`, `deriveChildTree`, `EmitNode`, `EmitClangASTNodes`, and `EmitClangDeclContext`; prioritization support reorders subclasses based on a supplied superclass name.
Dependencies/integration: built on `ASTTableGen.h` wrappers and LLVM TableGen records; generated macro tables are consumed elsewhere in Clang for node-kind enums/ranges and context registration.
Risks/study notes: contiguous first/last-range emission is a structural invariant; abstract nodes without children are fatal, and root detection rejects malformed hierarchies.
