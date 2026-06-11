# Research: sources/llvm-project/clang/lib/Tooling/Refactoring/Rename/RenamingAction.cpp

Source group: `group-005009-8f97c4c16e5b`
Grouped report: `Docs/researches/groups/group-005009-8f97c4c16e5b_research.md`

## `sources/llvm-project/clang/lib/Tooling/Refactoring/Rename/RenamingAction.cpp`
- Purpose: wires rename refactoring rules and AST consumers to find symbol occurrences and emit `AtomicChange`/`Replacement` edits for local and qualified rename flows.
- Important symbols: `findSymbolOccurrences()` resolves USRs from a `NamedDecl`; `RenameOccurrences::initiate()` finds the symbol at a selection and canonicalizes it; `QualifiedRenameRule::initiate()` resolves a fully-qualified name; `createRenameReplacements()` converts `SymbolOccurrences` plus `SymbolName` pieces into per-occurrence `AtomicChange`s.
- Integration: depends on `USRFinder`, `USRFindingAction`, `USRLocFinder`, `SymbolName`, Clang refactoring rule context, and `tooling::createRenameAtomicChanges()` for qualified renames. `RenamingAction::newASTConsumer()` and `QualifiedRenamingAction::newASTConsumer()` are the entry points used by frontend actions.
- Data flow: rule initiation resolves the declaration, occurrence discovery uses AST+USR matching, then replacements are grouped by file via `convertChangesToFileReplacements()`.
- Risks: multiple `FIXME`s show incomplete validation and duplication. New-name validity is not checked; multi-piece names are only partially supported; CLI-style consumers print errors to `errs()` instead of propagating them; local rename emits one `AtomicChange` per occurrence rather than a single transaction.
- Study notes: `RenamingASTConsumer` is the “legacy/local” path driven by old/new spelling and USRs, while `USRSymbolRenamer` uses the richer `createRenameAtomicChanges()` qualified-name machinery.
