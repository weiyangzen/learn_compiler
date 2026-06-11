# Research: sources/llvm-project/llvm/lib/Remarks/RemarkFormat.cpp

Source group: `group-006377-66f4f940a0ff`
Grouped report: `Docs/researches/groups/group-006377-66f4f940a0ff_research.md`

## `sources/llvm-project/llvm/lib/Remarks/RemarkFormat.cpp`
Purpose: parses user-selected remark formats and auto-detects format from magic bytes. Important symbols are `parseFormat`, `magicToFormat`, and `detectFormat`.

Dependencies: `StringSwitch` and bitstream/YAML container magic constants. Integration role: shared format-selection layer used by parser/serializer factories. Risks/study notes: YAML detection is heuristic (`--- ` or remarks YAML metadata magic), whereas empty input is treated as a valid bitstream file during auto-detection.
