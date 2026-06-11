# Research: sources/llvm-project/clang/test/CodeGen/PR4611-bitfield-layout.c

Source group: `group-005169-5f6076d474d1`
Grouped report: `Docs/researches/groups/group-005169-5f6076d474d1_research.md`

## `sources/llvm-project/clang/test/CodeGen/PR4611-bitfield-layout.c`
Purpose: layout regression for adjacent bitfields totaling 32 bits; the `object_entry` with fields `3 + 16 + 13` must lower to `type { i32 }` on i386; integration role is fixing ABI-visible record layout for packed bitfields; risk/study note: this is a structural ABI check, so any accidental padding change would be immediately visible.
