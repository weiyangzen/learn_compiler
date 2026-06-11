# Research: sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/Native/TpiHashing.h

Source group: `group-006188-f96ba95e0760`
Grouped report: `Docs/researches/groups/group-006188-f96ba95e0760_research.md`

## `sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/Native/TpiHashing.h`
Hash helpers for TPI/IPI type records. `hashTypeRecord` computes a type-record hash, while `TagRecordHash` bundles both full-record and forward-decl hashes for class/enum/union records using a small tagged union and `getRecord()`. Dependencies are CodeView type records and LLVM `Expected`; integration-wise this supports type lookup, deduplication, and forward-ref resolution. Risk/study note: the hand-rolled union in `TagRecordHash` needs careful lifetime handling in implementation.
