# Research: sources/llvm-project/clang/include/clang/ExtractAPI/Serialization/SymbolGraphSerializer.h

Source group: `group-004801-f2a51d5cbbeb`
Grouped report: `Docs/researches/groups/group-004801-f2a51d5cbbeb_research.md`

## `sources/llvm-project/clang/include/clang/ExtractAPI/Serialization/SymbolGraphSerializer.h`
Purpose: declares the serializer that converts an `APISet` into Symbol Graph Format JSON, including optional extension graphs for external modules.

Important symbols/configuration:
- `SymbolGraphSerializerOption` controls compactness and test labels.
- `ExtendedModule` groups `Symbols` and `Relationships` JSON arrays and provides mutation helpers.
- Serializer keeps `MainModule`, `ExtendedModules`, `Hierarchy`, ignore list, flags for testing/single-symbol mode, and `CurrentSymbol` bookkeeping.
- Relationship kinds are explicit: `MemberOf`, `InheritsFrom`, `ConformsTo`, `ExtensionTo`.
- Public entry points: `serializeMainSymbolGraph`, `serializeWithExtensionGraphs`, `serializeSingleSymbolSGF`.
- Overrides visitor methods for many record types to enrich JSON with kind-specific payload.

Dependencies:
- Builds on `APISetVisitor`, `API.h`, ignore lists, LLVM JSON types, string containers, version tuples, and output streams.

Integration role:
- Terminal stage of the ExtractAPI pipeline, turning collected semantic records into external interchange files.
- Handles module partitioning: symbols may emit into the main graph or into extension graphs keyed by external module name.

Risks:
- Serializer state is mutable across traversal (`CurrentSymbol`, `ModuleForCurrentSymbol`, `Hierarchy`), so reentrancy is not implied.
- Skip logic affects traversal itself to avoid serializing children of skipped parents; policy mistakes can silently drop subgraphs.
- Pointer returned from `ExtendedModule::addSymbol` is documented as unstable across insertions, so visit methods must be careful.
- External-module/category handling is policy-heavy and can change graph topology.

Study notes:
- Pair this with `APISetVisitor.h`: the serializer relies on visitor ordering to first build common record JSON then augment it in specialized `visit*` methods.
- The distinction between main vs extension graphs is a key architectural concern.
