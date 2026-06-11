# Research: sources/llvm-project/clang/lib/Lex/PreprocessingRecord.cpp

Source group: `group-004949-6f617d5897ff`
Grouped report: `Docs/researches/groups/group-004949-6f617d5897ff_research.md`

## `sources/llvm-project/clang/lib/Lex/PreprocessingRecord.cpp`
Purpose: stores a queryable record of preprocessing events for later consumers, including includes, macro definitions/expansions/references, and skipped conditional ranges.

- Important symbols/configuration:
  - Core storage/query: `PreprocessingRecord`, `getPreprocessedEntitiesInRange`, `getPreprocessedEntitiesInRangeSlow`, `findLocalPreprocessedEntitiesInRange`, `addPreprocessedEntity`, `getPreprocessedEntity`.
  - External-source support: `SetExternalSource`, `allocateLoadedEntities`, `getLoadedPreprocessedEntity`, `allocateSkippedRanges`, `ensureSkippedRangesLoaded`.
  - Event recording: `MacroDefined`, `MacroUndefined`, `MacroExpands`, `Ifdef`/`Ifndef`/`Defined` variants, `InclusionDirective`, `SourceRangeSkipped`.
  - Entity types visible here: `InclusionDirective`, `MacroDefinitionRecord`, `MacroExpansion`, generic `PreprocessedEntity`.
- Dependencies:
  - Driven by `PPCallbacks`-style events from the preprocessor.
  - Depends on `SourceManager` ordering, `MacroInfo`, `Token`, `IdentifierInfo`, and optional external deserialization source.
- Integration role:
  - Acts as the preprocessor-side event log consumed by later tooling/AST consumers.
  - Tracks both local entities and lazily-loaded external entities, using negative IDs for loaded entities and positive IDs for local ones.
  - Maintains `MacroDefinitions` so macro expansions can point back to definition records instead of just names.
- Risks:
  - Entity ordering is not always append-only; macro-expanded include names and reordered macro-argument expansions require insertion into the middle of `PreprocessedEntities`.
  - `findBeginLocalPreprocessedEntity` intentionally uses a manual search because end locations may be unordered; this is a sign that naive range assumptions are unsafe.
  - External entities may require partial deserialization just to answer file/range membership unless the source provides a shortcut.
- Study notes:
  - This file is about bookkeeping, not expansion logic.
  - Read `addPreprocessedEntity` carefully: it documents the non-monotonic ordering cases Clang must preserve.
  - `InclusionDirective` stores a copied filename string in allocator-owned memory, so entity lifetime is tied to the record arena.
