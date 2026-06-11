# Research: sources/llvm-project/clang/test/Driver/s390x-unaligned-symbols.c

Source group: `group-005819-7170f58a472f`
Grouped report: `Docs/researches/groups/group-005819-7170f58a472f_research.md`

## `sources/llvm-project/clang/test/Driver/s390x-unaligned-symbols.c`
Purpose: verifies `-munaligned-symbols`/`-mno-unaligned-symbols` translation into SystemZ target features. Important symbols are the emitted `"-target-feature" "+unaligned-symbols"` or `"-unaligned-symbols"` strings; integration role is ensuring frontend flags reach backend feature toggles, with the default case asserting absence of explicit emission. Risk: a future default-feature refactor could invalidate the negative default check.
