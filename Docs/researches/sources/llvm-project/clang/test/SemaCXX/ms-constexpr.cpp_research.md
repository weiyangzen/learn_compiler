# Research: sources/llvm-project/clang/test/SemaCXX/ms-constexpr.cpp

Source group: `group-006074-511779539651`
Grouped report: `Docs/researches/groups/group-006074-511779539651_research.md`

## `sources/llvm-project/clang/test/SemaCXX/ms-constexpr.cpp`
- `Purpose / integration`: Positive support test for `[[msvc::constexpr]]` on ordinary functions and return statements, plus a documented unsupported constructor case.
- `Key points`: `log2`, `get_value`, and `get_msconstexpr_true` demonstrate recursive and conditional constant evaluation via the extension; `S2` shows constructor support is still missing and causes `static_assert` failure. Study note: this file marks both the implemented surface and a known gap.
