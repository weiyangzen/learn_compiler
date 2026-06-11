# Research: sources/llvm-project/clang/test/CIR/CodeGen/constant-expr.cpp

Source group: `group-005056-e9e3def07b71`
Grouped report: `Docs/researches/groups/group-005056-e9e3def07b71_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/constant-expr.cpp`
- Purpose: ensures `consteval` member calls returning scalar, complex, and void are folded away at codegen sites.
- Important symbols/config: `StructWithConstEval` has `consteval_ret_complex`, `consteval_ret_int`, `consteval_ret_void`; CIR only emits constants/stores for the non-void results.
- Dependencies: `-std=c++20` and front-end constant evaluation of `consteval` methods.
- Integration role: validates that CIR receives materialized constants rather than runtime calls for `consteval`.
- Risks: only immediate calls on a local object; no template, reference, or aggregate-return coverage here.
- Study notes: the absence of any emitted call is the key assertion.
