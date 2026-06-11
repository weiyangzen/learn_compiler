# Research: sources/llvm-project/clang/include/clang/Basic/DebugOptions.def

Source group: `group-004787-1c488073c011`
Grouped report: `Docs/researches/groups/group-004787-1c488073c011_research.md`

## `sources/llvm-project/clang/include/clang/Basic/DebugOptions.def`
Companion option inventory specifically for debug-info-related codegen flags. It layers `DEBUGOPT`, `ENUM_DEBUGOPT`, and `VALUE_DEBUGOPT` on top of the generic codegen option macros and defines compression, DWARF/CodeView toggles, assignment tracking, debugger tuning, template-name verbosity, source hashing, embedded source, and related behavior. Its main integration is via inclusion from `CodeGenOptions.def`, so debug options become part of the same bitfield/accessor generation pipeline. Risk mirrors `CodeGenOptions.def`: enum widths, defaults, and compatibility annotations must match command-line semantics and module behavior.
