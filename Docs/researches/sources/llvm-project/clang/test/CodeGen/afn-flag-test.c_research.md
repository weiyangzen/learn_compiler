# Research: sources/llvm-project/clang/test/CodeGen/afn-flag-test.c

Source group: `group-005738-50db1d154e67`
Grouped report: `Docs/researches/groups/group-005738-50db1d154e67_research.md`

## `sources/llvm-project/clang/test/CodeGen/afn-flag-test.c`
Purpose: checks that `-fapprox-func` adds the LLVM `afn` fast-math call flag to libm-style calls. Important symbols/config: `afn_option_test`, external `exp`, and `CHECK-AFN` vs `CHECK-NO-AFN`; integration is frontend mapping from language flag to call-site FP attributes. Risks/study notes: this is a narrow call-site property, so optimizer or callee attributes should not be confused with the intended per-call emission.
