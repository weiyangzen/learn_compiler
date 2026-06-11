# Research: sources/llvm-project/clang/test/CodeGen/X86/fma-builtins.c

Source group: `group-005733-7a1efc6e7e6b`
Grouped report: `Docs/researches/groups/group-005733-7a1efc6e7e6b_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/fma-builtins.c`
Exercises the same Intel FMA builtin family in non-constrained mode, but adds extensive `TEST_CONSTEXPR` result checking through `builtin_test_helpers.h` and the new constant interpreter. Important patterns are generic `llvm.fma.*` lowering, scalar lane extraction/reinsertion for `ss/sd`, sign handling via inserted `fneg`, and direct x86 `vfmaddsub` intrinsics for alternating add/sub forms.

This is both a codegen and semantics regression suite: it proves compile-time evaluation matches expected fused results and lane preservation rules. Risks are that only representative inputs are used and assembly selection is not checked here; study note: use this alongside the constrained file to separate numeric semantics from strict-FP metadata handling.
