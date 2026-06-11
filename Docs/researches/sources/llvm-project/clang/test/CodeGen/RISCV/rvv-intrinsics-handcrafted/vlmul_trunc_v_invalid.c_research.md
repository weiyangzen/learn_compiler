# Research: sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-handcrafted/vlmul_trunc_v_invalid.c

Source group: `group-005708-0a4de85fed5f`
Grouped report: `Docs/researches/groups/group-005708-0a4de85fed5f_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-handcrafted/vlmul_trunc_v_invalid.c`
Purpose: negative test that invalid identity `vlmul_trunc` builtins are not declared. Important symbols/config: calls like `__riscv_vlmul_trunc_v_u64m2_u64m2(op1)` are expected to be undeclared, causing implicit-function-declaration and bad-return-type errors; `-verify` also checks the typo-suggestion notes pointing at the test function itself. Dependencies/integration: indirectly validates intrinsic generation rules in `<riscv_vector.h>` by asserting impossible variants never exist. Risks/study notes: diagnostic text is somewhat C-language-version sensitive, so this file is more brittle than range-check tests.
