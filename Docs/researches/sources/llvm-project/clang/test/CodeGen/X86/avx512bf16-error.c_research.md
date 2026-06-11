# Research: sources/llvm-project/clang/test/CodeGen/X86/avx512bf16-error.c

Source group: `group-005725-845372dd3a65`
Grouped report: `Docs/researches/groups/group-005725-845372dd3a65_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/avx512bf16-error.c`
Purpose: diagnostic coverage for BF16 type spelling and deprecation behavior.

Important symbols/configuration: `RUN:` uses `-fsyntax-only -verify`. Before including `<immintrin.h>`, use of `__bfloat16` is expected to fail with `unknown type name '__bfloat16'`. After inclusion, `__bfloat16` exists but is deprecated in favor of `__bf16`, and the test expects warnings plus a deprecation note.

Dependencies/integration role: this is a pure semantic/frontend test for type exposure through headers and deprecation annotations, not code generation.

Risks: highly sensitive to header policy. If Clang changes whether `__bfloat16` is predefined or how the deprecation is spelled, this test must change. It also depends on diagnostic counts (`3`) matching both parameters and return types.

Study notes: the main takeaway is that BF16 spelling support is header-mediated here, and Clang is steering users from `__bfloat16` to `__bf16`.
