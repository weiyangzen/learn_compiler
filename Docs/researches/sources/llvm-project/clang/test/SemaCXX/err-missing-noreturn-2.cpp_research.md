# Research: sources/llvm-project/clang/test/SemaCXX/err-missing-noreturn-2.cpp

Source group: `group-006072-c8e5acb67a61`
Grouped report: `Docs/researches/groups/group-006072-c8e5acb67a61_research.md`

## `sources/llvm-project/clang/test/SemaCXX/err-missing-noreturn-2.cpp`
- Purpose: verifies no false positive for missing return when constructing a `[[noreturn]]` object before a trailing statement.
- Important configuration: `-Wmissing-noreturn -Wreturn-type`, `expected-no-diagnostics`.
- Important symbols: `GH63009::S1` with `[[noreturn]]` constructor, `foo()`, `test_1()`.
- Dependencies/integration: depends on flow analysis understanding that construction of `S1` never returns, so subsequent missing-return analysis is irrelevant.
- Risks/study notes: protects against CFG/attribute analysis regressions around `[[noreturn]]` constructors.
