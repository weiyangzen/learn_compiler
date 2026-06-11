# Research: sources/llvm-project/clang/test/Driver/sparc-float.c

Source group: `group-005819-7170f58a472f`
Grouped report: `Docs/researches/groups/group-005819-7170f58a472f_research.md`

## `sources/llvm-project/clang/test/Driver/sparc-float.c`
Purpose: checks SPARC handling of `-mhard-float`, `-msoft-float`, and `-mfloat-abi={soft,hard}` on both 32- and 64-bit triples. Important behavior is emission or absence of `+soft-float` and proper rejection of invalid ABI values; integration role is keeping frontend float-ABI spelling aligned with SPARC backend features. Risk: last-flag-wins and alias handling can regress subtly.
