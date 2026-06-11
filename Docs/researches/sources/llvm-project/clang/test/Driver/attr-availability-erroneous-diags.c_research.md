# Research: sources/llvm-project/clang/test/Driver/attr-availability-erroneous-diags.c

Source group: `group-005805-ac50b339b52f`
Grouped report: `Docs/researches/groups/group-005805-ac50b339b52f_research.md`

## `sources/llvm-project/clang/test/Driver/attr-availability-erroneous-diags.c`
Purpose: regression test that availability diagnostics for `__attribute__((availability(...)))` stay specific and do not emit bogus “unknown” text. Important symbol is unavailable function `f0`.
