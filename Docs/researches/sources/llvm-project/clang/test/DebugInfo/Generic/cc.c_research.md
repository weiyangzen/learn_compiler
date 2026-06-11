# Research: sources/llvm-project/clang/test/DebugInfo/Generic/cc.c

Source group: `group-005802-9949ec4eac10`
Grouped report: `Docs/researches/groups/group-005802-9949ec4eac10_research.md`

## `sources/llvm-project/clang/test/DebugInfo/Generic/cc.c`
Purpose: checks calling-convention attributes map to the expected DWARF calling-convention codes across Linux, Windows, i386, x86_64, and ARM. Important symbols are the various `add_*` functions and attributes such as `ms_abi`, `regcall`, `stdcall`, `pcs("aapcs")`, `swiftcall`, etc. Integration is frontend attribute parsing to `DISubroutineType(cc:)`; risk is platform-conditional coverage and target-specific enum mapping changes.
