# Research: sources/llvm-project/clang/utils/TableGen/ClangTypeNodesEmitter.cpp

Source group: `group-006134-d9ffc48234a8`
Grouped report: `Docs/researches/groups/group-006134-d9ffc48234a8_research.md`

## `sources/llvm-project/clang/utils/TableGen/ClangTypeNodesEmitter.cpp`
- Purpose: Emits the x-macro database for Clang AST type nodes, classifying each node by canonicality/dependence/abstractness.
- Important symbols: `TypeNodeEmitter::emit()` writes fallback macro definitions, node invocations, always-canonical invocations, and cleanup `#undef`s. `emitNodeInvocations()` walks the type hierarchy via `visitASTNodeHierarchy<TypeNode>` and selects among `TYPE`, `ABSTRACT_TYPE`, `DEPENDENT_TYPE`, `NON_CANONICAL_TYPE`, and `NON_CANONICAL_UNLESS_DEPENDENT_TYPE`. `emitLastNodeInvocation()` emits `LAST_TYPE`.
- Dependencies/configuration: Uses `ASTTableGen.h` wrappers (`TypeNode`, `visitASTNodeHierarchy`, class-name constants like `AlwaysDependentClassName`) plus `Type`-hierarchy records in TableGen.
- Integration role: This is the canonical generated node list for many AST type metaprograms; consumers redefine the macros to generate enums, visitors, switches, or traits without duplicating hierarchy data.
- Risks: Classification is exclusive and enforced by fatal error if multiple category traits apply; that is good for correctness but makes schema evolution fragile. Emission depends on the traversal order supplied by `visitASTNodeHierarchy`, so hierarchy stability matters. Missing type records are a hard failure.
- Study notes: The main thing to learn is the macro taxonomy, not the mechanics. This file’s job is to encode type hierarchy plus semantic categories into one reusable macro stream.
