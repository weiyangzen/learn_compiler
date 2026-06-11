# Research: sources/llvm-project/clang/test/DebugInfo/Generic/split-debug-output.c

Source group: `group-005802-9949ec4eac10`
Grouped report: `Docs/researches/groups/group-005802-9949ec4eac10_research.md`

## `sources/llvm-project/clang/test/DebugInfo/Generic/split-debug-output.c`
Purpose: ensures DWARFv4 uses `DW_AT_GNU_dwo_name` and DWARFv5 uses `DW_AT_dwo_name` for split debug outputs. Key symbol is `f`. Integration is backend DWARF version differences; risk is emission spelling drift.
