# Research: sources/llvm-project/llvm/include/llvm/ExecutionEngine/JITLink/EHFrameSupport.h

Source group: `group-006190-9d537c023d3c`
Grouped report: `Docs/researches/groups/group-006190-9d537c023d3c_research.md`

## `sources/llvm-project/llvm/include/llvm/ExecutionEngine/JITLink/EHFrameSupport.h`
- Purpose: utilities for eh-frame inspection and section discovery. Important symbols are `EHFrameCFIBlockInspector` and `getEHFrameSection`.
- Dependencies / integration: assumes prior graph normalization by the DWARF splitter and EH-frame edge-fixer; `FromEdgeScan` classifies CIE vs FDE purely by outgoing-edge count/order. Risks and study notes: the API is assertion-heavy and invalid if blocks are modified after parsing.
