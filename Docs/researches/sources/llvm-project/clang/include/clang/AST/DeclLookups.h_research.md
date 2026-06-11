# Research: sources/llvm-project/clang/include/clang/AST/DeclLookups.h

Source group: `group-004767-a5af9e5e6518`
Grouped report: `Docs/researches/groups/group-004767-a5af9e5e6518_research.md`

## `sources/llvm-project/clang/include/clang/AST/DeclLookups.h`
Inline low-level lookup-range support for iterating every visible name stored in a `DeclContext`.

Important symbols:
- `DeclContext::all_lookups_iterator`: wraps `StoredDeclsMap::iterator` and yields `lookup_result` for each stored `DeclarationName`.
- `operator++` intentionally skips the synthetic `DeclarationName::getUsingDirectiveName()` entry so internal using-directive bookkeeping is not exposed as ordinary lookup results.
- `DeclContext::lookups()`: forces external visible storage completion if needed, builds the lookup table, and returns a `lookups_range`.
- `DeclContext::noload_lookups(bool PreserveInternalState)`: exposes the current lookup table without full external completion, optionally forcing lazy local lexical lookup loading.

Dependencies and integration:
- Depends on `DeclContextInternals.h` storage structures and `ExternalASTSource`.
- Uses `getPrimaryContext()`, `buildLookup()`, `getLookupPtr()`, and lazy-loading hooks defined on `DeclContext`.
- This is the bridge between raw lookup-map storage and API consumers that need to enumerate all names in a context.

Risks / sharp edges:
- `lookups()` may trigger external source population as a side effect, so it is not a pure read.
- `noload_lookups()` can still load local lexical lookups unless `PreserveInternalState` is true; callers need to choose based on whether they want observation or mutation/materialization.
- Skipping using-directive pseudo-entries is an API contract detail; code relying on full internal map contents must use lower-level storage instead.

Study notes:
- The main distinction is eager/complete enumeration (`lookups`) versus minimally invasive inspection (`noload_lookups`).
- Pair this with `StoredDeclsMap` from `DeclContextInternals.h` to understand the full name-lookup data flow.
