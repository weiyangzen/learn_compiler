# Research: sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/Native/NativeEnumLineNumbers.h

Source group: `group-006187-d99184cdcf84`
Grouped report: `Docs/researches/groups/group-006187-d99184cdcf84_research.md`

## `sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/Native/NativeEnumLineNumbers.h`
Purpose: native enumerator over line-number objects. Important symbols: `NativeEnumLineNumbers`, owning `std::vector<NativeLineNumber>`, and index/reset methods. Dependencies/integration: packages precomputed native line mappings into the common enumerator interface. Risks/study notes: results are materialized eagerly into a vector rather than streamed.
