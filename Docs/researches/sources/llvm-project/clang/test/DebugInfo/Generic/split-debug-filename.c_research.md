# Research: sources/llvm-project/clang/test/DebugInfo/Generic/split-debug-filename.c

Source group: `group-005802-9949ec4eac10`
Grouped report: `Docs/researches/groups/group-005802-9949ec4eac10_research.md`

## `sources/llvm-project/clang/test/DebugInfo/Generic/split-debug-filename.c`
Purpose: checks `splitDebugFilename` is recorded in the compile unit and `.dwo` sections are emitted only where expected. Important config is `-split-dwarf-file`, `-split-dwarf-output`, and object vs `.dwo` inspection. Integration is split DWARF file naming; risk is backend section-placement changes.
