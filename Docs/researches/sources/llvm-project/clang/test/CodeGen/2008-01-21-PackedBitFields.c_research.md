# Research: sources/llvm-project/clang/test/CodeGen/2008-01-21-PackedBitFields.c

Source group: `group-005102-ffaacd1f28dd`
Grouped report: `Docs/researches/groups/group-005102-ffaacd1f28dd_research.md`

## `sources/llvm-project/clang/test/CodeGen/2008-01-21-PackedBitFields.c`
Purpose: smoke test for packed/aligned double field after a bitfield. Key symbol is `struct x X = { 5, 3.0 }; double foo(void) { return X.v; }`; integration is layout/access.
