# Research: sources/llvm-project/llvm/lib/ABI/Targets/BPF.cpp

Source group: `group-006249-48c7769b0371`
Grouped report: `Docs/researches/groups/group-006249-48c7769b0371_research.md`

## `sources/llvm-project/llvm/lib/ABI/Targets/BPF.cpp`
This is the BPF-specific ABI classifier implemented as `BPFTargetInfo : TargetInfo`. The key logic is `classifyReturnType` and `classifyArgumentType`: zero-sized aggregates are ignored, small aggregates up to 128 bits are coerced into integer or 2x64-bit array register forms, large aggregates and very wide bit-int values are passed indirectly, and promotable integers use `ArgInfo::getExtend`. Dependencies are the ABI type system, `TypeBuilder`, alignment helpers, and casting utilities; integration role is target plug-in logic returned by `createBPFTargetInfo`. Risks/study notes: transparent unions unwrap to first field only, coercion rules are size-threshold based and BPF-specific, and bit-int handling over 128 bits is a visible special case worth cross-checking against backend expectations.
