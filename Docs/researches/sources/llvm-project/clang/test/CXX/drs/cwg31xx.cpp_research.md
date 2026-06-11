# Research: sources/llvm-project/clang/test/CXX/drs/cwg31xx.cpp

Source group: `group-005094-4df97a408e6c`
Grouped report: `Docs/researches/groups/group-005094-4df97a408e6c_research.md`

## `sources/llvm-project/clang/test/CXX/drs/cwg31xx.cpp`
Purpose: grouped 3100-series DR coverage, including raw string escapes, nested `noexcept`, structured binding to pinned types, lambda finality, and deleted constructor use in lambda captures. Important symbols/config: `cwg3106` raw string `R"(\u{1234})"`, `cwg3128` `noexcept(noexcept(f()))`, `cwg3135` tuple protocol over `Source`/`Pinned` to show structured binding copies, `cwg3151` inheriting from closure type, and `cwg3156` deleted `C(int)` used in init-capture inside unevaluated `decltype`. Dependencies/integration: both legacy and experimental constant interpreter runs use the same expectations. Risks/study notes: the duplicated RUN matrix means this file is also guarding parity between constant evaluators.
