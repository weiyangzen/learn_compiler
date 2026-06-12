# Research: sources/llvm-project/clang-tools-extra/clangd/index/YAMLSerialization.cpp

## Purpose
This file implements the human-readable YAML representation for clangd index files. It serializes and deserializes tagged YAML documents for symbols, reference bundles, relations, include graph sources, and compile commands, producing or consuming `IndexFileOut`/`IndexFileIn`.

## Important APIs/Data Structures
The public entry points are `writeYAML`, `readYAML`, and `toYAML` overloads for `Symbol`, ref bundles, `Relation`, and `Ref`. Internal YAML-facing structures include `VariantEntry`, `RefBundle`, `YPosition`, `YIncludeHeaderWithReferences`, and `CompileCommandYAML`. `NormalizedSymbolID`, `NormalizedPosition`, `NormalizedFileURI`, `NormalizedRefKind`, `NormalizedSymbolRole`, `NormalizedFileDigest`, and related wrappers bridge clangd's compact/string-lifetime-heavy data to LLVM YAML traits.

## Control Flow
`writeYAML` emits one YAML document per index entity, tagged as `!Symbol`, `!Refs`, `!Relations`, `!Source`, or `!Cmd`. `readYAML` loops through documents with `Yin.setCurrentDocument()`, yamlizes a `VariantEntry`, inserts the populated alternative into slab builders or include graph storage, and then advances to the next document. Include graph deserialization also fixes string references so node URIs and direct includes point into map keys with stable lifetimes.

## Dependencies
The file depends on LLVM YAML I/O, `UniqueStringSaver`, clang tooling `CompileCommand`, and clangd index types from `Symbol`, `Ref`, `Relation`, `Serialization`, `SymbolLocation`, `Headers`, and `SymbolOrigin`.

## Integration Points
It is selected by the higher-level serialization layer when `IndexFileFormat::YAML` is used. `dexp export`, `clangd-indexer -format=yaml`, debugging tools, and tests use these routines to inspect or round-trip static index data.

## Risks
YAML compatibility is tied to enum spellings and numeric flag encodings; changes to `Symbol`, `Ref`, `RelationKind`, or include-header semantics need mapping updates. `NormalizedFileURI` relies on `IO.getContext()` carrying a `UniqueStringSaver`; using the mapping without that context during input would create invalid pointers. Error handling is mostly delegated to LLVM YAML errors, so malformed optional documents can fail the whole read.

## Test/Build Signals
Build coverage comes through clangd index serialization targets. Useful tests are YAML round trips for symbols, refs, relations, include graphs, compile commands, malformed `SymbolID`/digest fields, and backward compatibility for optional fields such as flags and include directives.
