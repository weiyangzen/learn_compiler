# Research: sources/llvm-project/llvm/include/llvm/ExecutionEngine/JITLink/DWARFRecordSectionSplitter.h

Source group: `group-006190-9d537c023d3c`
Grouped report: `Docs/researches/groups/group-006190-9d537c023d3c_research.md`

## `sources/llvm-project/llvm/include/llvm/ExecutionEngine/JITLink/DWARFRecordSectionSplitter.h`
- Purpose: pass that splits DWARF-record sections into one block per record header. Important symbols are `DWARFRecordSectionSplitter::operator()` and `processBlock`.
- Dependencies / integration: operates on `LinkGraph` / `Block` and is meant to run before consumers that want record-granular EH/DWARF processing. Risks and study notes: header warns EH-frame use is unsafe without the companion edge fixer because FDE-to-CIE edges are not added here.
