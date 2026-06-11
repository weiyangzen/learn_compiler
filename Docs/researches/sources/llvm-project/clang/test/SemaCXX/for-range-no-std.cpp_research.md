# Research: sources/llvm-project/clang/test/SemaCXX/for-range-no-std.cpp

Source group: `group-006073-b0c1ccc398ae`
Grouped report: `Docs/researches/groups/group-006073-b0c1ccc398ae_research.md`

## `sources/llvm-project/clang/test/SemaCXX/for-range-no-std.cpp`
Purpose: ensures range-for does not require `std` support and instead uses member lookup/ADL directly. Symbols/config: simple `S`, empty `T`, free `begin/end` for `Range`, namespace `NS` with `ADL` and `NoADL`, plus a function-pointer array regression `PR11601`. Dependencies/integration: `-verify` in both C++11 and extension-enabled C++98 modes checks that member/ADL lookup alone enables range-for. Risks/study: this isolates core lookup behavior from library machinery, which is useful when debugging frontend-only range support.
