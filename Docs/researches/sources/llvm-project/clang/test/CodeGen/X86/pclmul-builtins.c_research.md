# Research: sources/llvm-project/clang/test/CodeGen/X86/pclmul-builtins.c

Source group: `group-005734-b596ec0bd316`
Grouped report: `Docs/researches/groups/group-005734-b596ec0bd316_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/pclmul-builtins.c`
Purpose: verifies `_mm_clmulepi64_si128` lowers to `@llvm.x86.pclmulqdq` and supports constexpr evaluation in C++ and the experimental interpreter. Important symbols are the intrinsic itself plus multiple `TEST_CONSTEXPR` cases covering all `imm8` lane-selection combinations and high-half results. Integration role: checks both backend intrinsic mapping and header-level constant-evaluation semantics for carry-less multiplication. Risk/study note: the constexpr cases are especially useful because this intrinsic has nontrivial bit-level semantics and an immediate operand.
