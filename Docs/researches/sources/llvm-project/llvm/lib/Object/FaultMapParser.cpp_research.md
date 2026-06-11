# Research: sources/llvm-project/llvm/lib/Object/FaultMapParser.cpp

Source group: `group-006367-709329f314cc`
Grouped report: `Docs/researches/groups/group-006367-709329f314cc_research.md`

## `sources/llvm-project/llvm/lib/Object/FaultMapParser.cpp`
- Purpose: output/formatting support for parsed fault map structures, not parsing itself.
- Important symbols/config: `printFaultType` plus `operator<<` overloads for `FunctionFaultInfoAccessor`, `FunctionInfoAccessor`, and `FaultMapParser` emit human-readable dumps of fault kinds, PCs, and function counts.
- Dependencies/integration: relies on accessors defined in `FaultMapParser.h`, `format_hex`, and `raw_ostream`; used by tools that need to print structured fault map contents.
- Risks/study notes: minimal logic here; the only real invariant is exhaustive handling of `FaultKind`, enforced with `llvm_unreachable`, so enum extension requires updating this printer.
