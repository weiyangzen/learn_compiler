# Research: sources/llvm-project/clang/test/DebugInfo/Generic/thinlto-split-dwarf.c

Source group: `group-005802-9949ec4eac10`
Grouped report: `Docs/researches/groups/group-005802-9949ec4eac10_research.md`

## `sources/llvm-project/clang/test/DebugInfo/Generic/thinlto-split-dwarf.c`
Purpose: ensures ThinLTO object generation with split DWARF keeps only the `dwo_name` in the native object while subprograms live in the `.dwo`. Important config is the two-stage `llvm-lto2` flow, `-fthinlto-index`, and DWARFv4/v5 checks. Integration spans ThinLTO import/indexing with split debug output placement; risk is pipeline-sensitive.
