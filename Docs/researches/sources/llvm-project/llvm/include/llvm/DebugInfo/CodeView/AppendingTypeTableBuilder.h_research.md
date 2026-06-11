# Research: sources/llvm-project/llvm/include/llvm/DebugInfo/CodeView/AppendingTypeTableBuilder.h

Source group: `group-006183-59c462cabfdc`
Grouped report: `Docs/researches/groups/group-006183-59c462cabfdc_research.md`

## `sources/llvm-project/llvm/include/llvm/DebugInfo/CodeView/AppendingTypeTableBuilder.h`
Purpose: mutable in-memory CodeView type stream builder that appends records and implements `TypeCollection`.

Key symbols/config: uses `BumpPtrAllocator`, `SimpleTypeSerializer`, and `SeenRecords`; supports iteration/lookups/replacement plus `insertRecordBytes`, `insertRecord`, and templated `writeLeafType`. Dependencies/integration: utility for generating or rewriting `.debug$T`/PDB type streams, including continuation records. Risks/study notes: indices are implicit by append order (`nextTypeIndex()`), so replacement vs insertion semantics matter for stable type references.
