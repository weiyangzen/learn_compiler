# Research: sources/llvm-project/clang/test/Preprocessor/macro_paste_bad.c

Source group: `group-006027-01c34e4e47d1`
Grouped report: `Docs/researches/groups/group-006027-01c34e4e47d1_research.md`

## `sources/llvm-project/clang/test/Preprocessor/macro_paste_bad.c`
Purpose: negative test suite for invalid token pasting and malformed `##` / `#` usage. Important symbols include `XYZ`, `XXYZ`, macros `a`..`j` with bad `##` positions, poisoned identifier `BLARG`, synthetic `VA`, `LOG_ON_ERROR`, and PR21379 brace-initializer cases. Integration role: validates hard errors in macro definition parsing and expansion diagnostics. Risk/study note: this file mixes parse-time macro-definition errors with expansion-time invalid-token and poisoned-identifier failures.
