# Research: sources/llvm-project/llvm/lib/DebugInfo/GSYM/GsymCreator.cpp

Source group: `group-006324-31d77be8fcff`
Grouped report: `Docs/researches/groups/group-006324-31d77be8fcff_research.md`

## `sources/llvm-project/llvm/lib/DebugInfo/GSYM/GsymCreator.cpp`
- Purpose: mutable builder for GSYM files, including string/file interning, function collection, dedup/finalization, and segmented output support.
- Important symbols: `insertFile`, `insertString`, `prepareMergedFunctions`, `finalize`, `encodeFileTable`, `copyFunctionInfo`, `saveSegments`, and `createSegment`.
- Dependencies: `StringTableBuilder`, `FileWriter`, `FunctionInfo`, `LineTable`, `OutputAggregator`, path utilities, and internal locking via `Mutex`.
- Integration role: central assembly point for all GSYM-producing workflows, including DWARF transformation and optional YAML callsite augmentation.
- Risks: many invariants are deferred until `finalize`; before that, functions may overlap or duplicate. Name replacement logic for mangled vs short names is heuristic. Segmentation relies on cached encodings and copied string/file tables staying consistent.
- Study notes: `finalize` performs the important pruning/ordering pass, including overlap warnings, symbol-table-vs-debug-info replacement, and last-zero-size-function fixup using valid text ranges.
