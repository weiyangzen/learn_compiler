# Research: sources/llvm-project/clang/test/CodeGen/arm64-be-bitfield.c

Source group: `group-005750-b4535251e69e`
Grouped report: `Docs/researches/groups/group-005750-b4535251e69e_research.md`

## `sources/llvm-project/clang/test/CodeGen/arm64-be-bitfield.c`
Purpose: big-endian bitfield layout/codegen test for a small packed-by-storage aggregate. The key symbol is `struct bt3` and `callee_b0f`, with `-fdump-record-layouts-simple` plus IR checks proving the aggregate is coerced through `i64`, its high 32 bits are used on BE, and `b2` lives at offset 22 in a 32-bit storage unit. There are no external dependencies beyond Clang’s record-layout dumper. Integration role: validates that record layout and argument coercion agree for BE AArch64. Risk/study note: if BE coercion or `CGBitFieldInfo` offset computation changes, the load/shift sequence here will break first.
