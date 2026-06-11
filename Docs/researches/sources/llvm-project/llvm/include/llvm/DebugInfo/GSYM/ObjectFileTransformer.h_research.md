# Research: sources/llvm-project/llvm/include/llvm/DebugInfo/GSYM/ObjectFileTransformer.h

Source group: `group-006186-24594d81ed08`
Grouped report: `Docs/researches/groups/group-006186-24594d81ed08_research.md`

## `sources/llvm-project/llvm/include/llvm/DebugInfo/GSYM/ObjectFileTransformer.h`
Declares the object-file-side feeder that extracts UUIDs and symbol-table functions into a `GsymCreator`. The single `convert` API depends on `object::ObjectFile`, `OutputAggregator`, and `GsymCreator`, positioning it alongside `DwarfTransformer` as the non-DWARF population path. Integration role is important because symbol tables can provide fallback/basic `FunctionInfo` even without rich debug data. Study note: this header shows the pipeline is additive: object-file symbols and DWARF can both contribute to final GSYM content.
