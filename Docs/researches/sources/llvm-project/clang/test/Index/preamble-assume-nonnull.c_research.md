# Research: sources/llvm-project/clang/test/Index/preamble-assume-nonnull.c

Source group: `group-005831-0993c43c1d7e`
Grouped report: `Docs/researches/groups/group-005831-0993c43c1d7e_research.md`

## `sources/llvm-project/clang/test/Index/preamble-assume-nonnull.c`
Purpose: smoke-test that `#pragma clang assume_nonnull` in the preamble does not produce errors in libclang editing mode. The code is intentionally tiny.

Important symbols/configuration: `#pragma clang assume_nonnull begin/end` around `void foo(int *x);` and `--implicit-check-not "error:"`. Dependencies are nullability pragma parsing and preamble construction. Risk is limited to preamble-state handling around pragma scopes.

Study notes: there is no AST-content assertion; success is purely “parse cleanly under libclang.”
