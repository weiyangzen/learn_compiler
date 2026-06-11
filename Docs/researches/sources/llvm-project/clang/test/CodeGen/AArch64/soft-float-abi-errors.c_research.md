# Research: sources/llvm-project/clang/test/CodeGen/AArch64/soft-float-abi-errors.c

Source group: `group-005121-adf280401d12`
Grouped report: `Docs/researches/groups/group-005121-adf280401d12_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/soft-float-abi-errors.c`
Purpose: negative diagnostic coverage for AArch64 hard-float ABI selection when the target lacks FP hardware support.

Important symbols/configuration: `RUN` lines use `-verify` with `fp-hard`, `nofp-soft`, `nofp-hard`, and an optimized `nofp-hard-opt` mode. The file defines plain FP arguments/returns, HFA/non-HFA structs, inline/always_inline cases, extern calls, variadic calls, and function-pointer calls to exercise when Clang must reject ABI-incompatible code.

Dependencies/integration role: depends on Clang semantic/CodeGen ABI validation for `-target-abi aapcs` vs `aapcs-soft` and target feature `fp-armv8`. It anchors error wording and when diagnostics are emitted, especially around codegen-triggered inline cases.

Risks: subtle because some errors are intentionally phase-sensitive: unused inline functions are allowed, optimized codegen of used inline functions diagnoses, and `always_inline` changes behavior even at `-O0`. This file will catch regressions in those distinctions.

Study notes: the key boundary is ABI impact, not mere use of FP syntax. Local FP expressions/variables are allowed; passing/returning FP or HFA values under hard-float-without-FPU is not.
