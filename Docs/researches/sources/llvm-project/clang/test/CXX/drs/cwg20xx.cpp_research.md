# Research: sources/llvm-project/clang/test/CXX/drs/cwg20xx.cpp

Source group: `group-005094-4df97a408e6c`
Grouped report: `Docs/researches/groups/group-005094-4df97a408e6c_research.md`

## `sources/llvm-project/clang/test/CXX/drs/cwg20xx.cpp`
Purpose: grouped `-verify` coverage for selected CWG 2000-series DRs. Important symbols/config: `cwg2007` checks dependent type lookup staying unevaluated until later use, `cwg2049` checks `nullptr` as pointer NTTP in C++23, `cwg2061` covers inline namespaces plus explicit specializations, `cwg2076` brace-elision / user-defined conversion rules, and `cwg2083` is the largest block covering odr-use in locals, constexpr objects, references, lambdas, and member pointers. Dependencies/integration: pure Sema/constant-eval test with many version guards, especially C++11+ behavior shifts. Risks/study notes: `cwg2083` contains several `FIXME` expectations for over-diagnosis, so it is fragile when odr-use logic changes; this file is a good entry point for Clang’s local-entity capture and constant-evaluation rules.
