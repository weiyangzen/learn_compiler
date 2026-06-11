# Research: sources/llvm-project/clang/test/Driver/Xclangas.s

Source group: `group-005803-e46718fd265c`
Grouped report: `Docs/researches/groups/group-005803-e46718fd265c_research.md`

## `sources/llvm-project/clang/test/Driver/Xclangas.s`
Purpose: verifies `-Xclangas` and `-Xclangas=` are forwarded to `-cc1as`. Important detail is target-feature pair `-target-feature +v5t`; test is XFAIL on AIX. Risk/study: assembler-frontend argument forwarding only.
