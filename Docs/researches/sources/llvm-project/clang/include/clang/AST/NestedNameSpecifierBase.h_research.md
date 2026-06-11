# Research: sources/llvm-project/clang/include/clang/AST/NestedNameSpecifierBase.h

Source group: `group-004771-6fc0e21979c9`
Grouped report: `Docs/researches/groups/group-004771-6fc0e21979c9_research.md`

## `sources/llvm-project/clang/include/clang/AST/NestedNameSpecifierBase.h`
- Purpose: defines the core representation of C++ nested-name-specifiers and source-location builders.
- Important symbols: `NestedNameSpecifier` stores either special flags (`Null`, `Global`, `Invalid`) or tagged pointers to `Type`, namespace forms, or Microsoft `__super`; `NamespaceAndPrefixStorage` interns namespace+prefix pairs; `NestedNameSpecifierLoc` and `NestedNameSpecifierLocBuilder` pack source-location payloads for full qualifiers.
- Dependencies/configuration: depends on dependence flags, diagnostics streaming, `FoldingSet`, pointer-like traits, and `TypeLoc`. `NumLowBitsAvailable` exposes pointer-tagging constraints to LLVM utilities.
- Integration role: this is the canonical AST representation for qualified-name prefixes, including printing, dependence classification, canonicalization hooks, and location construction for parser/Sema.
- Risks: representation is compact but subtle: pointer bits encode kind, some namespace forms inline global/null prefix cases, and source-location buffers are manually allocated/copied/freed. `NestedNameSpecifierLocBuilder` intentionally uses raw buffers because other parser structures rely on memcpy-ability.
- Study notes: the design trades simplicity for interning and compactness. The distinction between semantic representation (`NestedNameSpecifier`) and location-augmented representation (`NestedNameSpecifierLoc`) is central.
