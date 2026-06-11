# Research: sources/llvm-project/clang/test/Preprocessor/macro_fn_disable_expand.c

Source group: `group-006027-01c34e4e47d1`
Grouped report: `Docs/researches/groups/group-006027-01c34e4e47d1_research.md`

## `sources/llvm-project/clang/test/Preprocessor/macro_fn_disable_expand.c`
Purpose: verifies that function-like macros are not spuriously expanded when passed around as arguments, and that directive text inside arguments still contributes correct tokens. Important symbols are `foo`, `m`, `w`, and PR4438/PR5163’s `C`, with nested `#if` inside a macro invocation. Integration role: stresses disable-set behavior and argument token collection across directives. Study note: the `42` check is specifically for GCC compatibility in argument lexing/rescan.
