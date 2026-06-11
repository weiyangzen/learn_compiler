# Research: sources/llvm-project/clang/test/Sema/warn-infinity-nan-disabled-lnx.cpp

Source group: `group-006059-37736eecc786`
Grouped report: `Docs/researches/groups/group-006059-37736eecc786_research.md`

## `sources/llvm-project/clang/test/Sema/warn-infinity-nan-disabled-lnx.cpp`
- Purpose: verifies warnings when infinity/NaN semantics are disabled via PowerPC floating-point options and code still references infinity/NaN through macros, builtins, library calls, or `numeric_limits`.
- Important symbols/config: many `%clang_cc1` runs with `-menable-no-infs`, `-menable-no-nans`, `-funsafe-math-optimizations`, and different verify prefixes; defines `NAN`/`INFINITY` via builtins; mocks `std::isinf/isnan/isfinite/isunordered` and `std::numeric_limits`.
- Dependencies/integration: tied to Clang’s target/FP-option semantic checks and macro-expansion-aware diagnostics; distinguishes between `std::numeric_limits` in namespace `std` and unrelated global `numeric_limits`.
- Risks/study notes: the test is sensitive to exact macro provenance and wording like “via a macro”; it also contains typo-like declarations (`isfinte`) but they are irrelevant because only warning behavior matters.
