# Research: sources/llvm-project/clang/test/CIR/CodeGen/long-double-inc-dec.cpp

Source group: `group-005059-cbbde0b53228`
Grouped report: `Docs/researches/groups/group-005059-cbbde0b53228_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/long-double-inc-dec.cpp`
- Purpose: verifies pre/post increment and decrement on `long double` across three target representations.
- Important symbols/configuration: compiled with `-mlong-double-64`, `-80`, and `-128`; functions `do_pre_inc`, `do_post_inc`, `do_pre_dec`, `do_post_dec`; CIR uses `cir.inc`/`cir.dec` on `!cir.long_double<!...>`.
- Dependencies/integration: couples frontend target options to CIR long-double type selection and LLVM `fadd` constants of the matching FP type.
- Risks/study notes: post-inc/post-dec must preserve original value in CIR via a return slot; OGCG often returns the SSA value directly, so this test also documents representation differences.
