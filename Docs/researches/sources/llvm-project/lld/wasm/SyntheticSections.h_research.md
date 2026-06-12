# Research: sources/llvm-project/lld/wasm/SyntheticSections.h

## Purpose
Declares linker-created WebAssembly output sections and their shared machinery. These classes represent sections that do not come directly from input object section bytes, including type/import/function/table/memory/global/tag/export/start/elem/datacount/linking/name/producers/target_features/reloc/build_id/dylink sections.

## Important APIs/Data Structures
- `SyntheticSection` extends `OutputSection`, owns a string body and header, and provides `writeBody`, `assignIndexes`, `finalizeContents`, and stream access.
- `WasmInitEntry` records constructor function symbol plus priority.
- `ImportKey<T>` deduplicates imports by wasm type plus import module/name and supplies `DenseMapInfo` support.
- Section-specific classes maintain typed vectors such as `ImportSection::importedSymbols`, `FunctionSection::inputFunctions`, `GlobalSection::internalGotSymbols`, and `ExportSection::exports`.
- `OutStruct` is the global bundle of synthetic section singletons used across the wasm writer.

## Control Flow
The writer constructs these objects, populates them during import/export/type/index/layout calculation, calls `assignIndexes` where applicable, and later `finalizeContents` calls each `writeBody` before section headers are created. `isNeeded` determines which sections are emitted.

## Dependencies
Includes `OutputSections.h`, LLVM ADT containers, wasm traits, and relies on many local forward-declared wasm linker concepts such as symbols, input elements, and output segments. It uses global `ctx` settings in several inline `isNeeded` methods.

## Integration Points
`Writer.cpp` owns lifecycle and output ordering. `SyntheticSections.cpp` implements body encoding. `WriterUtils` supplies low-level wasm binary encoding helpers. `out` gives other wasm linker components direct access to section state such as import counts and type lookup.

## Risks
`OutStruct` creates tight global coupling and ordering requirements: sections such as imports must be sealed before dependent indexes are assigned. `DenseMapInfo<ImportKey<T>>` depends on correct type hashing and tombstone/empty behavior. Some `isNeeded` and count methods assert sealed/finalized state.

## Test/Build Signals
Compilation validates class declarations and DenseMap integration. Linker tests should exercise section presence/absence, import deduplication, passive data counts, name/producers stripping, build-id emission, relocatable linking metadata, and dylink metadata.
