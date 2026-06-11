# Research: sources/llvm-project/llvm/lib/CGData/CodeGenDataReader.cpp

Source group: `group-006268-2def6c5f0b20`
Grouped report: `Docs/researches/groups/group-006268-2def6c5f0b20_research.md`

## `sources/llvm-project/llvm/lib/CGData/CodeGenDataReader.cpp`
Implements format detection and parsing for CGData inputs, supporting indexed binary format, a text/YAML format, and direct merging from object-file sections named via `getCodeGenDataSectionName`. Important controls are hidden opts `indexed-codegen-data-read-function-map-names` and `indexed-codegen-data-lazy-loading`; `IndexedCodeGenDataReader::read` parses header offsets and optionally lazy-loads the stable function map, while `TextCodeGenDataReader::read` parses a small header followed by YAML docs. Risks/study notes: format detection is heuristic for text, record deserializers advance raw pointers with limited local bounds checking, and lazy loading optimizes production consumption but complicates debugging and invariants.
