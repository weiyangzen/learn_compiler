# Research: sources/llvm-project/clang/test/Preprocessor/macro_fn_comma_swallow2.c

Source group: `group-006027-01c34e4e47d1`
Grouped report: `Docs/researches/groups/group-006027-01c34e4e47d1_research.md`

## `sources/llvm-project/clang/test/Preprocessor/macro_fn_comma_swallow2.c`
Purpose: cross-dialect comparison of variadic comma swallowing in GCC, C99/C11 strict, C++, MS compatibility, and named-GNU-arg forms. Important symbols are variadic macros `A`..`E`, optionally redefined with named `__VA_ARGS__...`, with `FileCheck` prefixes `GCC`, `C99`, and `MS`. Integration role: serves as behavior matrix for Clang’s dialect emulation. Risk/study note: the `FIXME` documents a known MS-mode discrepancy for case `3(d)`.
