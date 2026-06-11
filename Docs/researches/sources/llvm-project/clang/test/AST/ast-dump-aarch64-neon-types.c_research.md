# Research: sources/llvm-project/clang/test/AST/ast-dump-aarch64-neon-types.c

Source group: `group-005014-167549e6fa97`
Grouped report: `Docs/researches/groups/group-005014-167549e6fa97_research.md`

## `sources/llvm-project/clang/test/AST/ast-dump-aarch64-neon-types.c`
Purpose: verifies that AArch64 exposes NEON/AAPCS64 builtin vector typedefs even without `arm_neon.h`, while non-AArch64 targets reject them. The file enumerates many scalar/vector/poly/bfloat/mfloat types, including `__mfp8`, and uses `expected-error` annotations for `x86_64` and `arm-linux-gnu`. Integration is target-predeclared type injection; risk is broad surface area, so a single target-policy change can cascade through many checks.
