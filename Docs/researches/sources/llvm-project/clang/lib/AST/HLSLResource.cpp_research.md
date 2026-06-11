# Research: sources/llvm-project/clang/lib/AST/HLSLResource.cpp

Source group: `group-004832-e78fde4d06ff`
Grouped report: `Docs/researches/groups/group-004832-e78fde4d06ff_research.md`

## `sources/llvm-project/clang/lib/AST/HLSLResource.cpp`
- Purpose: implements helper methods for constructing embedded HLSL resource names.
- Important symbols: `EmbeddedResourceNameBuilder::pushBaseName`, `pushName`, `pushArrayIndex`, and `pushBaseNameHierarchy`.
- Dependencies: uses `llvm::StringRef`, `llvm::raw_svector_ostream`, `CXXRecordDecl`, and builder-owned state `Name` plus `Offsets`; assumes delimiter constants like `FieldDelim`, `BaseClassDelim`, and `ArrayIndexDelim` are defined in the corresponding header.
- Integration role: this is shared naming logic used during HLSL resource analysis in Sema/CodeGen, especially for nested fields, base-subobject paths, and array elements.
- Risks: `pushBaseNameHierarchy` hard-asserts single inheritance and successful base walking, reflecting an HLSL-specific structural assumption; offset tracking must stay consistent with appended delimiters for later consumers.
- Study notes: the file is small, but it encodes the canonical serialized naming scheme, so delimiter choices and offset pushes are the key details.
