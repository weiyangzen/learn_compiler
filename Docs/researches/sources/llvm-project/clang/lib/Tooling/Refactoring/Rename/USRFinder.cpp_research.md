# Research: sources/llvm-project/clang/lib/Tooling/Refactoring/Rename/USRFinder.cpp

Source group: `group-005009-8f97c4c16e5b`
Grouped report: `Docs/researches/groups/group-005009-8f97c4c16e5b_research.md`

## `sources/llvm-project/clang/lib/Tooling/Refactoring/Rename/USRFinder.cpp`
- Purpose: finds declarations by cursor location or qualified name, and converts declarations to USRs.
- Important symbols: `NamedDeclOccurrenceFindingVisitor` walks symbol occurrences and tests whether a point lies within every reported `NameRange`; `getNamedDeclAt()` prunes top-level decls before traversal; `NamedDeclFindingVisitor` matches `getQualifiedNameAsString()`; `getUSRForDecl()` wraps `index::generateUSRForDecl`.
- Dependencies: uses `RecursiveSymbolVisitor` for occurrence-aware traversal and `RecursiveASTVisitor` for declaration-name search; depends on `SourceManager` ordering and unified symbol resolution generation.
- Integration: `RenameOccurrences` and `USRFindingAction` use these helpers to resolve the starting declaration for rename.
- Risks: point-in-range logic has a documented missing test for `Point == End`; top-level pruning is heuristic; `getUSRForDecl()` returns empty string on failure/null and callers must treat that carefully.
- Study notes: qualified-name lookup accepts both `A::B` and `::A::B`, which is important for CLI-facing rename commands.
