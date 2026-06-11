# Research: sources/llvm-project/clang/test/DebugInfo/Generic/builtin-preserve-access-index-array.c

Source group: `group-005802-9949ec4eac10`
Grouped report: `Docs/researches/groups/group-005802-9949ec4eac10_research.md`

## `sources/llvm-project/clang/test/DebugInfo/Generic/builtin-preserve-access-index-array.c`
Purpose: verifies `__builtin_preserve_access_index` on a struct-array access emits both preserve-access intrinsics and matching debug metadata nodes. Important symbols are `struct s1`, `unit1`, `llvm.preserve.struct.access.index`, and `llvm.preserve.array.access.index`. Integration role is BPF-style typed access preservation tied back to `DICompositeType`; risk is sensitivity to intrinsic signatures and metadata attachment rules.
