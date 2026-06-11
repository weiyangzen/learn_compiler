# Research: sources/llvm-project/clang/test/CIR/CodeGenBuiltins/builtin-bit-clz-ctz-target.cpp

Source group: `group-005068-178579f3fa81`
Grouped report: `Docs/researches/groups/group-005068-178579f3fa81_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGenBuiltins/builtin-bit-clz-ctz-target.cpp`
- Purpose: target-sensitive regression test that `__builtin_clz/__builtin_ctz` honor `isCLZForZeroUndef()` differences between AArch64 and x86.
- Important symbols: `test_builtin_ctz`/`clz` check whether CIR emits `poison_zero` and whether LLVM uses `llvm.cttz/ctlz(..., i1 true|false)`; `test_builtin_ctzg_fallback` and `clzg_fallback` show that fallback forms always use poison semantics internally and then select the fallback on zero.
- Dependencies/integration/risk/study notes: depends on target lowering policy, not just builtin syntax; the main regression risk is forgetting to thread target-specific zero semantics through CIR, which would silently change UB/defined-behavior boundaries.
