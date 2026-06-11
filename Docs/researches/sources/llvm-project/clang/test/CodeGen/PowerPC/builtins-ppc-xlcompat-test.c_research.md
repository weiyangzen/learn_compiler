# Research: sources/llvm-project/clang/test/CodeGen/PowerPC/builtins-ppc-xlcompat-test.c

Source group: `group-005173-5b0fd9b8c53e`
Grouped report: `Docs/researches/groups/group-005173-5b0fd9b8c53e_research.md`

## `sources/llvm-project/clang/test/CodeGen/PowerPC/builtins-ppc-xlcompat-test.c`
- Purpose: tests Power9 exponent-compare and data-classification builtins plus missing-feature diagnostics.
- Important symbols: `__builtin_ppc_compare_exp_uo/lt/gt/eq`, `__builtin_ppc_test_data_class`, and XL aliases `__compare_exp_*`, `__test_data_class`.
- Dependencies/config: positive `pwr9` runs; negative runs for non-Power9 and for `-vsx`.
- Integration role: validates frontend routing to `llvm.ppc.compare.exp.*` and `llvm.ppc.test.data.class.*` plus precise feature requirement reporting.
- Risks/study notes: this file is diagnostic-heavy; it is especially useful for understanding that these builtins require both `isa-v30-instructions` and `vsx`.
