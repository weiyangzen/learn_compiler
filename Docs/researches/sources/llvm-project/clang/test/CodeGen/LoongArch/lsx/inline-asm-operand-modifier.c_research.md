# Research: sources/llvm-project/clang/test/CodeGen/LoongArch/lsx/inline-asm-operand-modifier.c

Source group: `group-005169-5f6076d474d1`
Grouped report: `Docs/researches/groups/group-005169-5f6076d474d1_research.md`

## `sources/llvm-project/clang/test/CodeGen/LoongArch/lsx/inline-asm-operand-modifier.c`
Purpose: verifies LoongArch LSX operand-modifier lowering for inline asm; the core symbol is `test_w`, where `asm volatile ("vldi %w0, 1" : "=f"(v2i64_r))` must become `asm ... "vldi ${0:w}, 1"` in IR; integration role is locking frontend formatting of target-specific asm operand modifiers; risk/study note: this checks one modifier on one vector output and not broader modifier/constraint combinations.
