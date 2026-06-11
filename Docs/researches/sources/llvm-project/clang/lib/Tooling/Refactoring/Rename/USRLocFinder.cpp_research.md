# Research: sources/llvm-project/clang/lib/Tooling/Refactoring/Rename/USRLocFinder.cpp

Source group: `group-005009-8f97c4c16e5b`
Grouped report: `Docs/researches/groups/group-005009-8f97c4c16e5b_research.md`

## `sources/llvm-project/clang/lib/Tooling/Refactoring/Rename/USRLocFinder.cpp`
- Purpose: finds concrete source locations for USR-based renames and builds replacement-ready rename ranges, including qualification rewriting.
- Important symbols: `USRLocFindingASTVisitor` collects simple `SymbolOccurrences` by scanning symbol occurrences and checking token text against the previous name; `RenameLocFinder` is the richer visitor that records `RenameInfo {Begin, End, FromDecl, Context, Specifier, IgnorePrefixQualifiers}` for declarations, member refs, designated initializers, constructor initializers, `DeclRefExpr`, `TypeLoc`, `UsingDecl`, and nested-name specifiers.
- Dependencies: uses `RecursiveSymbolVisitor`, `RecursiveASTVisitor`, `Lexer`, `ParentMapContext`, `Lookup::replaceNestedName`, `USRFinder`, and many AST type-location classes.
- Integration: `getOccurrencesOfUSRs()` supports simple local rename; `createRenameAtomicChanges()` powers qualified rename and namespace-aware edits.
- Qualification logic: declaration/definition sites can strip prefixes; other references call `replaceNestedName()` or fall back to fully-qualified text when `DeclContext` is the translation unit.
- Risks: many edge cases are called out. Multi-piece names are not supported in `USRLocFindingASTVisitor`; macros are only partly normalized; several paths use `llvm_unreachable` for unsupported `TypeLoc` classes; using-decls need explicit post-pass handling; there are FIXME notes around enum constants, ancestor lookup with multiple parents, and global-scope qualification shortening.
- Study notes: this file contains the hardest rename semantics in the subset. The distinction between “simple token occurrence match” and “semantic rename info with context/specifiers” is central.
