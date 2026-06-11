# Research: sources/llvm-project/llvm/include/llvm/Demangle/MicrosoftDemangleNodes.h

Source group: `group-006189-3d9d132520a2`
Grouped report: `Docs/researches/groups/group-006189-3d9d132520a2_research.md`

## `sources/llvm-project/llvm/include/llvm/Demangle/MicrosoftDemangleNodes.h`
- Purpose: AST model for the MSVC demangler, plus the enums that define qualifiers, calling conventions, intrinsic operators, symbol kinds, and output flags.
- Important symbols/configuration: `Node` and `TypeNode` are the core output interfaces; `NodeKind` is range-partitioned so many `classof` helpers depend on enum interval layout; `FunctionSignatureNode`, `PointerTypeNode`, `TagTypeNode`, `ArrayTypeNode`, `QualifiedNameNode`, and `SymbolNode` subclasses represent most demangled structure; `PointerAuthQualifierNode` covers `__ptrauth` arguments.
- Dependencies: uses `DemangleConfig.h`, standard containers/views, and aliases `itanium_demangle::OutputBuffer` rather than defining a separate printer. Most `output` methods are only declared here and implemented elsewhere.
- Integration role: this is the structural contract between the Microsoft parser and stringification code. The parser in `MicrosoftDemangle.h` allocates and wires these nodes; renderers consume them through `outputPre/outputPost/output`.
- Risks: raw pointers and arena ownership mean lifetime is external and non-obvious; incorrect `NodeKind` range edits can silently break LLVM-style RTTI via `classof`; formatting behavior depends on `OutputFlags`, so callers can get materially different output from the same tree.
- Study notes: separate the model into three layers while reading: identifiers, types, and symbols. `FunctionSignatureNode` and `QualifiedNameNode` are the main hubs that connect those layers.
