# Research: sources/llvm-project/clang/lib/AST/NestedNameSpecifier.cpp

Source group: `group-004834-c0c51d0b7b18`
Grouped report: `Docs/researches/groups/group-004834-c0c51d0b7b18_research.md`

## `sources/llvm-project/clang/lib/AST/NestedNameSpecifier.cpp`
Purpose: implements storage, printing, dependence classification, and source-location building for C++ `NestedNameSpecifier` / `NestedNameSpecifierLoc` representations such as `::`, `ns::`, `T::`, and `__super::`.

Important symbols/configuration:
- `NestedNameSpecifier::MakeNamespaceAndPrefixStorage` interns namespace+prefix pairs in `ASTContext` using a `FoldingSet`, ensuring structural sharing.
- `NestedNameSpecifier::isFullyQualified` and `getDependence` are core semantic queries; dependence propagates through type prefixes and treats `__super` as dependent when its record context is dependent.
- `print` renders the specifier with policy-sensitive type printing and optional trailing `::`.
- `NestedNameSpecifierLocBuilder` owns the transient serialized source-location payload for building `NestedNameSpecifierLoc`. It supports `Make`, `Extend`, `MakeGlobal`, `MakeMicrosoftSuper`, `PushTrivial`, `Adopt`, `getWithLocInContext`.

Dependencies:
- Tied to `ASTContext` allocation and interning facilities.
- Uses `TypeLoc` opaque data for type-specifier location storage.
- Relies on `PrintingPolicy`, `LangOptions`, `SourceLocation`, and `Decl`/`DeclCXX` abstractions.

Integration role:
- Provides the canonical AST representation for qualified lookup prefixes used throughout parsing, semantic analysis, pretty-printing, and AST serialization-like in-memory storage.
- `NestedNameSpecifierLocBuilder` bridges semantic qualifiers and exact source spelling, allowing downstream consumers to preserve token locations for diagnostics, rewriting, and tooling.

Risks:
- The location builder manually manages raw byte buffers with ownership encoded via `BufferCapacity == 0`; this is efficient but subtle and easy to misuse if invariants change.
- `PushTrivial` synthesizes “bogus but well-formed” locations for reconstructed qualifiers; consumers must not treat them as faithful source spellings.
- Buffer serialization stores raw pointers (`TypeLoc` opaque data, AST-context-owned memory assumptions), so lifetime assumptions are tightly coupled to `ASTContext`.

Study notes:
- The semantic half is small: `isFullyQualified`, `getDependence`, `print`.
- The rest of the file is mostly about compact location-data construction and ownership transfer; track `Buffer`, `BufferSize`, and `BufferCapacity` carefully.
- `Adopt` vs `getWithLocInContext` is the key distinction: borrowed ASTContext memory versus copied temporary storage.
