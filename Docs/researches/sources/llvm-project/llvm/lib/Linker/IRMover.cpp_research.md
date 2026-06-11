# Research: sources/llvm-project/llvm/lib/Linker/IRMover.cpp

Source group: `group-006355-e139db909a4f`
Grouped report: `Docs/researches/groups/group-006355-e139db909a4f_research.md`

## `sources/llvm-project/llvm/lib/Linker/IRMover.cpp`
Purpose: implements the low-level IR mover/linker that clones globals, remaps types/metadata, merges module flags, and supports lazy materialization during IR linking and ThinLTO importing.

Important symbols/configuration:
- `TypeMapTy` is central: it builds source-to-destination type mappings, deduplicates identified structs, and handles isomorphism/name-collision cases.
- `IRLinker` owns linking state: `ValueMap`, `IndirectSymbolValueMap`, `Mapper`, worklists, shared metadata map, import mode, and RAUW deferral.
- `linkGlobalValueProto`, `linkGlobalValueBody`, `linkFunctionBody`, `linkAppendingVarProto`, and `linkModuleFlagsMetadata` are the major linking operations.
- `prepareCompileUnitsForImport` strips some debug-info payloads during ThinLTO import to avoid redundant imported metadata.
- `updateAttributes` removes `nocallback` from linked functions/call sites because the cross-module guarantee no longer holds.

Dependencies:
- Heavy use of IR classes, `ValueMapper`, metadata APIs, module flags upgrade helpers, `ModuleSymbolTable`, and target triples.
- Consumes `IRMover` containers like `IdentifiedStructTypeSet` and `NamedMDNodesT`.

Integration role:
- This is the engine underneath higher-level `Linker::linkModules` and ThinLTO import flows. `IRMover::move()` constructs an `IRLinker` and executes the transfer into the composite module.

Risks:
- Type-mapping and struct deduplication are delicate; the code mutates source struct names to reduce renaming churn.
- Metadata linking is staged after body linking, and late references are intentionally blocked with `DoneLinkingBodies`; changes can easily reintroduce invalid references.
- Appending globals and module flags have specialized merge rules with fatal errors on incompatible combinations.
- Lazy materialization plus deferred RAUW means ordering matters; premature deletion would invalidate mapper-held pointers.

Study notes:
- Start with `IRLinker::run()`, then trace `materialize()` and `linkGlobalValueProto()`.
- The import path is not just “partial linking”; it deliberately suppresses some inline asm and debug-info propagation.
