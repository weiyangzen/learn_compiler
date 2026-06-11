# Research: sources/llvm-project/clang/test/Sema/attr-callback.c

Source group: `group-006047-b1010955bbc6`
Grouped report: `Docs/researches/groups/group-006047-b1010955bbc6_research.md`

## `sources/llvm-project/clang/test/Sema/attr-callback.c`
Purpose: positive acceptance test for valid `callback` attribute spellings in both positional and named forms, including repeated parameter forwarding and sentinel placeholders. Important symbols are `no_args`, `args_1/2/3`, and `no_argsb` through `args_3c`. Dependencies are the same callback attribute machinery as the broken test. Integration role: establishes the supported declaration patterns that analysis passes may rely on. Risk/study note: this file intentionally expects no diagnostics, so any parser tightening here would be a compatibility regression.
