# Research: sources/llvm-project/clang/include/clang/AST/DataCollection.h

Source group: `group-004764-6df1596cacb2`
Grouped report: `Docs/researches/groups/group-004764-6df1596cacb2_research.md`

## `sources/llvm-project/clang/include/clang/AST/DataCollection.h`
- Purpose: helper APIs for collecting normalized data from AST nodes, especially statement data collection.
- Important symbols: `getMacroStack(SourceLocation, ASTContext&)` and overloaded `addDataToConsumer` templates for `StringRef`, `QualType`, and integral/enum-like data.
- Dependencies: `ASTContext.h`, LLVM `StringRef`, and template type traits used in the generic overload.
- Integration role: utility layer for analysis code that hashes or serializes AST features, with the header comment explicitly pointing to generated `StmtDataCollectors.inc` usage.
- Risks: the generic integral overload serializes raw bytes of the in-memory value, which is fine for same-process consumers but not a portable/stable external format; the expected consumer interface (`update(StringRef)`) is convention-based, not enforced by a concept.
- Study notes: `getMacroStack` is for expansion provenance rather than token text; `QualType` is normalized through `getAsString()`, which may matter for canonicalization expectations.
