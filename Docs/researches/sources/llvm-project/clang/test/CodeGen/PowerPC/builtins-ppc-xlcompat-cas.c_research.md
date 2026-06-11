# Research: sources/llvm-project/clang/test/CodeGen/PowerPC/builtins-ppc-xlcompat-cas.c

Source group: `group-005173-5b0fd9b8c53e`
Grouped report: `Docs/researches/groups/group-005173-5b0fd9b8c53e_research.md`

## `sources/llvm-project/clang/test/CodeGen/PowerPC/builtins-ppc-xlcompat-cas.c`
- Purpose: tests XL-compatible compare-and-swap wrappers lowering to LLVM `cmpxchg`.
- Important symbols: `test_builtin_ppc_compare_and_swap` for 32-bit `int`, `test_builtin_ppc_compare_and_swaplp` for 64-bit `long`.
- Dependencies/config: Power8 64-bit Linux/Little-Endian test environment; checks expect `cmpxchg weak volatile ... monotonic monotonic`.
- Integration role: validates that XL builtins mutate the expected-value pointer and return success as `int`, matching classic compare-and-swap APIs.
- Risks/study notes: because the test uses stack locals, it focuses on IR shape rather than target instructions; note the old value is written back through the second pointer argument.
