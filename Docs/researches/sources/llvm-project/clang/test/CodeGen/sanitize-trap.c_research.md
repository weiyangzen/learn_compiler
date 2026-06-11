# Research: sources/llvm-project/clang/test/CodeGen/sanitize-trap.c

Source group: `group-005774-3bb178e3e5ce`
Grouped report: `Docs/researches/groups/group-005774-3bb178e3e5ce_research.md`

## `sources/llvm-project/clang/test/CodeGen/sanitize-trap.c`
Purpose: verifies selective trap mode for integer-divide-by-zero while signed-overflow remains recover/runtime-checked. Important symbol is `f`; checks assert the CFG branches to `llvm.ubsantrap(i8 3)` for zero divisor, but uses `__ubsan_handle_divrem_overflow` for the `INT_MIN / -1` overflow case. Dependencies are Linux x86_64 UBSan trap lowering; integration role is mixed trap/runtime policy in one operation. Risk/study notes: division has two distinct failure modes, and the test ensures only the requested one becomes a hard trap.
