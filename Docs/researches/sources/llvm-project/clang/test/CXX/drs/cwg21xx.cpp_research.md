# Research: sources/llvm-project/clang/test/CXX/drs/cwg21xx.cpp

Source group: `group-005094-4df97a408e6c`
Grouped report: `Docs/researches/groups/group-005094-4df97a408e6c_research.md`

## `sources/llvm-project/clang/test/CXX/drs/cwg21xx.cpp`
Purpose: grouped coverage for CWG 2100-2199 issues. Important symbols/config: `cwg2100` contrasts value-dependent address NTTPs with non-dependent integral NTTPs, `cwg2126` explores constant-evaluation of lifetime-extended temporaries, `cwg2137` initializer-list constructor preference/deletion, `cwg2141` type definitions inside `new` / `alignof` / `sizeof`, `cwg2171` triviality traits on non-const copy operations, and `cwg2180` deleted defaulted assignments through inaccessible virtual bases. Dependencies/integration: mostly Sema and trait intrinsics, with many C++11+ gates. Risks/study notes: several sections rely on exact wording around deleted special members and constant-expression lifetime notes; `cwg2126` is especially useful for temporary materialization rules.
