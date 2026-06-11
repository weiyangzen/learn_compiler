# Research: sources/llvm-project/clang/test/CXX/drs/cwg1xx.cpp

Source group: `group-005094-4df97a408e6c`
Grouped report: `Docs/researches/groups/group-005094-4df97a408e6c_research.md`

## `sources/llvm-project/clang/test/CXX/drs/cwg1xx.cpp`
Purpose: large `-verify` regression file for early CWG defect reports 100-199 across C++98 through C++2c. Important symbols/config: `static_assert` and `__enable_constant_folding` shims, many issue-scoped namespaces (`cwg100`, `cwg126`, `cwg166`, etc), and version-tagged expected diagnostics such as `cxx98-14-error` / `since-cxx17-error`. Dependencies/integration: exercises Clang semantic analysis, constant evaluation, overload resolution, friendship, access control, exception specifications, ABI-adjacent catch-spec behavior, and extension diagnostics; `RUN` lines rely on `%clang_cc1` with `-verify-directives`. Risks/study notes: very dense and intentionally mixed with `FIXME`s, so failures can come from parser, Sema, or changed wording; several sections explicitly document current implementation gaps (`cwg126`, `cwg138`, `cwg165`, `cwg168`, `cwg176`), making this file useful as a map of known nonconformances as much as a pass/fail test.
