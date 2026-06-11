# Research: sources/llvm-project/clang/test/CodeGen/PR2001-bitfield-reload.c

Source group: `group-005169-5f6076d474d1`
Grouped report: `Docs/researches/groups/group-005169-5f6076d474d1_research.md`

## `sources/llvm-project/clang/test/CodeGen/PR2001-bitfield-reload.c`
Purpose: verifies the value of a bitfield assignment expression is the stored/truncated bitfield value, not the raw RHS; `foo` assigns `i` into a signed 2-bit field and `bar` checks `foo(-5) == -1`, with IR expected to constant-fold to `ret i32 1`; integration role is protecting C bitfield semantics through optimization; risk/study note: only a tiny signed bitfield case is covered.
