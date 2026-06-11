# Research: sources/llvm-project/clang/include/clang/AST/NestedNameSpecifier.h

Source group: `group-004771-6fc0e21979c9`
Grouped report: `Docs/researches/groups/group-004771-6fc0e21979c9_research.md`

## `sources/llvm-project/clang/include/clang/AST/NestedNameSpecifier.h`
- Purpose: completes inline implementation details for `NestedNameSpecifier` and `NestedNameSpecifierLoc`.
- Important symbols: `getKind()` decodes stored-vs-flag forms; namespace prefixes are stored in several encodings (`NamespaceOrSuper`, `NamespaceWithGlobal`, `NamespaceWithNamespace`) to avoid extra allocation; `getCanonical()` canonicalizes namespace/type qualifiers; `NestedNameSpecifierLoc` computes packed source-location layout and ranges.
- Dependencies/configuration: depends on `Decl`, `Type`, `TypeLoc`, and the base header’s storage format. DenseMap specializations are provided for both `NestedNameSpecifier` and `NestedNameSpecifierLoc`.
- Integration role: this is the inline decoding/canonicalization layer for C++ qualified-name prefixes used pervasively by parsing, name lookup, templates, and diagnostics.
- Risks: storage is tightly bit-packed and relies on specific low-bit availability; `llvm_unreachable` guards many invalid combinations rather than recovering. Location layout computation is manual and varies by qualifier kind, so any future storage-kind change must update these helpers consistently.
- Study notes: read this together with `NestedNameSpecifierBase.h`; the base header defines the representation, this one defines most observable behavior.
