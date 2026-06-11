# Research: sources/llvm-project/clang/test/SemaCXX/cxx-delayed-typo-correction-crashes.cpp

Source group: `group-006068-51d1137cd58a`
Grouped report: `Docs/researches/groups/group-006068-51d1137cd58a_research.md`

## `sources/llvm-project/clang/test/SemaCXX/cxx-delayed-typo-correction-crashes.cpp`
Purpose: crash-regression coverage for delayed typo correction in malformed C++ constructs. Each namespace isolates a GitHub issue and mixes invalid parsing with typo-suggestion paths (`uint` vs `int`, `tms` vs `tm`, misspelled `elefant_*` identifiers). Dependencies are only Clang’s `-verify` harness and the typo-correction / parser / sema interplay. Integration role: protects recovery codepaths where diagnostics are emitted after the parser has already entered an ambiguous or broken state. Risk/study note: many checks are intentionally about “don’t crash” rather than ideal wording, and the `FIXME` in `GH32903` documents a current diagnostic gap for the missing `A(...)` call itself.
