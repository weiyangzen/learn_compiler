# Research: sources/llvm-project/clang/test/CodeGen/Mips/musttail-visibility.c

Source group: `group-005169-5f6076d474d1`
Grouped report: `Docs/researches/groups/group-005169-5f6076d474d1_research.md`

## `sources/llvm-project/clang/test/CodeGen/Mips/musttail-visibility.c`
Purpose: confirms hidden and protected visibility are sufficient for MIPS `musttail`; important symbols are `hidden_func`, `protected_func`, `call_hidden`, and `call_protected`, all under `-verify` expecting success; integration role is tying visibility semantics to DSO-local tail-call eligibility; risk/study note: `default_func` is intentionally unused, so default-visibility rejection is implied rather than directly asserted here.
