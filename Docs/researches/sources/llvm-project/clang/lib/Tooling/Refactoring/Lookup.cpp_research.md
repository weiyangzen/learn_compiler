# Research: sources/llvm-project/clang/lib/Tooling/Refactoring/Lookup.cpp

Source group: `group-005008-b084b5d89042`
Grouped report: `Docs/researches/groups/group-005008-b084b5d89042_research.md`

## `sources/llvm-project/clang/lib/Tooling/Refactoring/Lookup.cpp`

- Purpose: helper routines for namespace-sensitive name replacement during refactoring, especially when updating nested-name specifiers.
- Important symbols: `getAllNamedNamespaces`, `usingFromDifferentCanonicalNamespace`, `getBestNamespaceSubstr`, `disambiguateSpellingInScope`, `replaceNestedName`.
- Core logic: analyzes lexical and semantic namespace chains, strips redundant qualification when possible, and re-adds qualifiers when an unqualified/partially qualified spelling would become ambiguous in the use context.
- Dependencies: AST decl/decl-context/name lookup APIs, source manager ordering, `NestedNameSpecifier`.
- Integration role: supports rename/refactor operations that must rewrite qualified names without breaking lookup.
- Risks: comments explicitly say it does not account for `using namespace`; ambiguity checks are scope/name based and conservative; behavior differs for forward declarations and global namespace cases.
- Study notes: `replaceNestedName` encodes the main policy decision tree; the ambiguity routine is where most subtle rename behavior comes from.
