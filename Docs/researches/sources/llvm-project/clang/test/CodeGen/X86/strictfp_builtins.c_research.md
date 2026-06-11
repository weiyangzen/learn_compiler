# Research: sources/llvm-project/clang/test/CodeGen/X86/strictfp_builtins.c

Source group: `group-005735-6c98b9652032`
Grouped report: `Docs/researches/groups/group-005735-6c98b9652032_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/strictfp_builtins.c`
- Purpose: regression test for strict-FP classification builtins on `long double` under trapping FP mode.
- Key symbols/config: `#pragma float_control(except, on)`, helper `p`, macro `P(n,args)`, `__builtin_isinf/isfinite/isnan`; generated checks target `llvm.is.fpclass.f80`.
- Dependencies/integration: depends on `printf` declaration and x87 `x86_fp80` ABI on x86_64 target; verifies Clang chooses fpclass intrinsics even in strict FP mode.
- Risks/study notes: important because these builtins should not accidentally introduce arithmetic or exception-sensitive lowering; the file is narrow but checks the exact classification masks.
