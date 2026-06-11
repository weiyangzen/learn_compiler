# Research: sources/llvm-project/llvm/include/llvm/Analysis/TargetLibraryInfoImpl.td

Source group: `group-006162-c716e6ce1ac7`
Grouped report: `Docs/researches/groups/group-006162-c716e6ce1ac7_research.md`

## `sources/llvm-project/llvm/include/llvm/Analysis/TargetLibraryInfoImpl.td`
Purpose: defines the TableGen schema underlying TLI’s generated library metadata. Important symbols: `FuncArgType` plus canonical argument/return kinds (`Void`, `Int`, `Long`, `SizeT`, `Flt`, `Dbl`, `Ptr`, `Ellip`, `Same`, etc.), and `TargetLibCall` with fields `Name`, `String`, `ReturnType`, and `ArgumentTypes`. Dependencies are only TableGen primitives, and `TargetLibraryInfo.td` builds on this vocabulary. Risks/study notes: this type taxonomy is intentionally coarse (`LDbl` and `Floating` are broad, `Same` is positional), so downstream prototype validation must interpret these categories carefully rather than as exact C types.
